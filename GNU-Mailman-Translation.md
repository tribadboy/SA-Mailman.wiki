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
  
  
##10.1. 消息的剖析