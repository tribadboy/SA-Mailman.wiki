#**GNU Mailman**  翻译
###_Barry Warsaw_         
源自《The Architecture of Open Source Applications》II 第十章
  
_[http://aosabook.org/en/mailman.html](http://aosabook.org/en/mailman.html)_
***
![picture](http://aosabook.org/images/cover2.jpg)
***
[GNU Mailman](http://www.list.org/)是一款管理邮件列表的免费软件。几乎所有书写或使用免费和开源软件的人都会遇到了一个邮件列表。邮件列表可以以讨论为基础或以公告为基础，在这两者间有着各种类型的变化。有时邮件列表在Usenet的新闻组上是相互连通的，或者有类似的服务如[Gmane](http://gmane.org/)。邮件列表通常包含一些档案，这些档案涵盖了已发布到邮件列表的所有信息的历史记录。
  
GNU Mailman在20世纪90年代初期出现，当时John Viega编写了第一个版本来使得球迷与初期的戴夫马休斯乐队相互联系，而乐队的成员是他在大学的朋友。在90年代中期，这个早期的版本引起了Python社区的关注，那时Python领域的中心已不再是[CWI](http://www.cwi.nl/)这个荷兰的科学研究院，而是转到了[CNRI](http://www.cnri.reston.va.us/)，在美国弗吉尼亚雷斯顿的国家研究创始公司。那时，CNRI这在使用Majordomo（一款基于Perl的邮件列表管理器）来运行各种类型的与Python相关的邮件列表。当然，这不仅会为Python世界维持大量的Perl代码。更重要的是，由于它的设计，我们发现，为了我们的目修改Majordomo（如添加最小的反垃圾邮件措施）太难了。
  
Ken Manheimer在许多早起的Mailman工作中提供了许多帮助，并且许多优秀的开发者在那时也为Mailman做了很大贡献。今天，Mark Sapiro维护着稳定的2.1版本分支，而Barry Warsaw，本章的作者，正全神贯注于全新的3.0版本。
  
许多John提出的最初的体系结构设计一直到Mailman的第三版分支仍旧存留在代码之中，并且在其稳定的版本中可见。在之后的章节中，我将介绍一些在Mailman1和2中有问题的设计决策，并且我们是如何在Mailman3中处理它们的。
  
在早期Mailman 1的时代，我们遇到许多问题，如信息丢失，或由bug引起的信息一遍又一遍的反复传送。这促使我们明晰了两个在Mailman走向成功的道路上非常重要的准则：
* 没有一条信息应该丢失。
* 没有一条信息应该被传送多次。
  
在Mailman 2中我们重新设计了信息处理系统来保证这两个原则总是最重要的。这部分的系统到现在已经稳定至少十年了，并且是Mailman到现在无所不在的一个重要原因。尽管这个子系统在Mailman 3中进行了现代化处理，这个设计和实现在很大程度上保持不变。
  
  
##10.1. 报文的解析
  
Mailman中一个核心数据结构便是邮件报文（email message），表现为一个报文对象（message object）。系统中的许多接口、函数和方法，有三个参数：邮件列表对象、报文对象和当系统中的报文被加工时用于记录和传达状态的元数据字典。
  
![Figure 10.1: A MIME multipart/mixed message containing text, images, and an audio file](http://aosabook.org/images/mailman/mime.png)
######Figure 10.1: A MIME  `multipart/mixed` message containing text, images, and an audio file
  
在它的表面，邮件报文是一个简单的对象。它由许多的被称为表头的由冒号分隔的键-值对组成，后面跟一个空行，将表头从报文中分离出来。这种结构的表示方法应是很容易被语法分析、生成、推理、操纵的，但事实上它很快就变得非常复杂。有无数的RFC来描述所有可能发生的变化，例如处理复杂的数据类型，如图像，音频等等。电子邮件可以包含ASCII英文，或是任何存在的语言和字符集。一封电子邮件报文的基本结构已经被其他协议一遍又一遍借鉴，如NNTP和HTTP，但每个稍有不同。我们对于Mailman 的工作已经演化成几个库来处理这种格式的变化（通常被称为“RFC822”，建立于1982年[IEFT 标准](http://www.faqs.org/rfcs/rfc822.html)）。电子邮件库最初的开发是为了GNU Mailman从而使用了Python标准库，在此开发得以继续并且符合更多的标准，变得更加健壮。
   
电子邮件可以作为其他类型数据的容器，正如各种MIME标准定义的那样。一个容器报文部件（message part）可以给一张图像，一些音频，或只是任何类型的二进制或文本数据编码，这囊括了其他容器部件。在邮件阅读器中，这些被称为附件。图10.1展示了一个复杂的MIME报文的结构。有实线边框的框架作为容器部件，虚线边框的框架是被二进制数据编码的Base64， 点实线边框的框架代表普通的文本信息。
  
容器部件还可以任意嵌套；这些被称为混合部件（multiparts），事实上可以变得更深。但是，不管它的复杂性，任何电子邮件都可以被建模为一棵树，它有一个单独的报文对象作为根节点。在Mailman中，我们常称之为报文对象树，并参考其根报文对象来传递这可树。图10.2显示了图10.1中的混合部件报文的对象树。
  
![图10.2](http://aosabook.org/images/mailman/tree.png)
######Figure 10.2: Message object tree of a complex MIME email message