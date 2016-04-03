##GNU Mailman 阅读报告及笔记
####[_文档地址_](http://aosabook.org/en/mailman.html)
####[_翻译地址_](https://github.com/tribadboy/SA-Mailman/wiki/GNU-Mailman-Translation)
####[_代码地址_](https://github.com/terencehonles/mailman)
<br>
######简介：一个用来管理电子邮件讨论和邮件列表的软件,可与Web项目集成,轻松管理邮件的订阅账号,内置归档、自动转发处理、内容过滤、 摘要传送、反垃圾过滤器等功能.
***
##文档阅读
  
#####由于本人第一次接触Python，在Python语言中可能连个初学者都算不上。为了尽量能够理解Mailman的源代码，只能一边翻看《Python核心编程》一边学习。更为糟糕的是，这篇Mailman的相关文档在图灵社区中恰恰没有翻译，故文档的翻译也成了件不确定的事情。在这样艰苦的条件下，不免会出现如文档的理解偏差、代码的混淆等这样那样的问题。在此望各位看官尽量理解，如发现任何疏漏或错误之处，敬请指正。
***

##前言
 
### _原文：_ 
> GNU Mailman is free software for managing mailing lists. Almost everybody who writes or uses free and open source software has encountered a mailing list.Mailing lists can be discussion-based or announcement-based, with all kinds of variations in between.。。。。。。
  
### _讨论：_ 
  
如其所说，邮件列表的起源可以追溯至1975年，至今约有四十年的历史了。邮件列表是互联网最早的社区形式之一，用于各种群体之间的信息交流和信息发布。在互联网时代的早期，计算机的数量不多，网络条件有限，而正如现在的微信群聊，邮件列表一开始赋予了群体交流与讨论的工具的作用。
  
邮件列表一开始便分为了讨论型(discussion-based)和公告型(announcement-based)。“公告型”：通常由一个管理者向小组中的所有成员发送信息，如电子杂志、新闻邮件等；“讨论型”（讨论组）：所有的成员都可以向组内的其他成员发送信息，其操作过程简单来说就是发一个邮件到小组的公共电子邮件，通过系统处理后，将这封邮件分发给组内所有成员。（参考百度百科）
  
<br>
### _原文：_
> This early version came to the attention of the Python community in the mid-'90s, when the center of the Python universe had moved from CWI, a scientific research institute in the Netherlands, to CNRI, the Corporation for National Research Initiatives in Reston, Virginia, USA. 。。。。。。
  
### _参考:_
  
Python的作者，Guido von Rossum，荷兰人。1982年，Guido从阿姆斯特丹大学获得了数学和计算机硕士学位。1989年，为了打发圣诞节假期，Guido开始写Python语言的编译/解释器。Python来自Guido所挚爱的电视剧Monty Python's Flying Circus (BBC1960-1970年代播放的室内情景幽默剧，以当时的英国生活为素材)。他希望这个新的叫做Python的语言，能实现他的理念(一种C和shell之间，功能全面，易学易用，可拓展的语言)。
  
CWI (Centrum Wiskunde & Informatica, 数学和计算机研究所)。
  
CNRI （美国全国研究创新联合会 Corporation for National Research Initiatives)。CNRI是罗伯特.卡恩于1986年亲自领导创建的，为美国信息基础设施研究和发展提供指导和资金支持的非赢利组织，同时也执行IETF的秘书处职能。
  
<br>
### _原文:_
  
> Many of the original architectural decisions John made have lived on in the code right up until the Mailman 3 branch, and can still be seen in the stable branch. In the sections that follow, I'll describe some of the more problematic design decisions in Mailman 1 and 2, and how we've addressed them in Mailman 3.。。。。。。
  
### _参考：_
  
Mailman 3，此版本中核心引擎支持关系数据库，能够通过 REST+JSON API 接口展示其功能。此外，更新了 Web 用户界面后，用户体验更加友好。此版本中需要 Python 3.4 的支持，而 Postorius 和HyperKitty 则只需要 Python 2.7 的支持
  

***
##10.1 报文的解析（The Anatomy of a Message）
 
######一个MIME格式的报文结构
![一个MIME格式的报文结构](http://aosabook.org/images/mailman/mime.png)
  
######该报文的报文对象树
![该报文的报文对象树](http://aosabook.org/images/mailman/tree.png)
  
### _参考：_
  
multipart类型:
  
MIME邮件中各种不同类型的内容是分段存储的，各个段的排列方式、位置信息都通过Content-Type域的multipart类型来定义。multipart类型主要有三种子类型：mixed、alternative、related。具体格式包括：
  
* multipart/mixed类型
  
* multipart/alternative类型
  
* multipart/related类型
  
（引述自他人博客，详情请参看[http://blog.csdn.net/spritzdance/article/details/5362220](http://blog.csdn.net/spritzdance/article/details/5362220))
  
<br>
### _代码解析：_
  
位置： /src/mailman/email/message.py
  
    class Message(email.message.Message):
       def __init__(self):
          # We need a version number so that we can optimize __setstate__().`
          self.__version__ = VERSION
          ......
          ......
  
下述是在源文件中对该类的一个简单介绍
  
>"""Standard Mailman message object.
  
>
  
>This is a subclass of email.message.Message but provides a slightly extended
  
>interface which is more convenient for use inside Mailman.  It also supports
  
>safe pickle deserialization, even if the email package adds additional Message
  
>attributes.
  
>"""
  
<br>
  
* 首先说明，从上述链接下载的源代码中导入了大量的python内嵌模块，因此这些模块的代码并不在该文件目录中，本人的python安装包中只有少数的内置模块给出了源代码，其余的均在DLL中而无法直接查看。故本人又下载了python的源代码便于进行比对分析，采用的版本为python 2.7,下载地址为[https://www.python.org/ftp/python/2.7/](https://www.python.org/ftp/python/2.7/)。
  
<br>
### _具体分析：_
  
参看Message的基类内嵌模块email.message.Message代码（python2.7）：
  
    class Message:
        """Basic message object.
    
        A message object is defined as something that has a bunch of RFC 2822
        headers and a payload.  It may optionally have an envelope header
        (a.k.a. Unix-From or From_ header).  If the message is a container (i.e. a
        multipart or a message/rfc822), then the payload is a list of Message
        objects, otherwise it is a string.
    
        Message objects implement part of the `mapping' interface, which assumes
        there is exactly one occurrance of the header per message.  Some headers
        do in fact appear multiple times (e.g. Received) and for those headers,
        you must use the explicit API to set or get all the headers.  Not all of
        the mapping methods are implemented.
        """
        def __init__(self):
            self._headers = []
            self._unixfrom = None
            self._payload = None
            self._charset = None
            # Defaults for multipart messages
            self.preamble = self.epilogue = None
            self.defects = []
            # Default content type
            self._default_type = 'text/plain'
            ......
<br>
  
根据文档的描述，再查看上述初始化方法，便可以清晰地知道一个Message对象的大致组成部分。包括了表头_headers,如果该报文是一个容器（multipart container），那么payload便代表报文对象组成的列表。默认内容类型为'text/plain'，由上面的图示我们知道还有multipart/alternative、audio/mp3等格式。_charset表示了具体的字符集合，表明这个字符集合并不限定于某种编码（看下述内容）。

由下面的代码（该Mailman中的Message对象中的一个方法），可以看出电子邮件是可以包含ASCII英文的，照应了文中提到的“电子邮件可以包含ASCII英文，或是任何存在的语言和字符集”。但在使用之前，正如该方法，将表头中的值统一转换成了Unicode形式，该类中部分其他方法也有类似性质。
  
    def get(self, name, failobj=None):
        # Ensure that header values are unicodes.
        value = email.message.Message.get(self, name, failobj)
        if isinstance(value, str):
            return unicode(value, 'ascii')
        return value
  
<br>
在内嵌模块email.message.Message(Python 2.7)中：
  
    def get_params(self, failobj=None, header='content-type', unquote=True):
            """Return the message's Content-Type parameters, as a list.
    
            The elements of the returned list are 2-tuples of key/value pairs, as
            split on the `=' sign.  The left hand side of the `=' is the key,
            while the right hand side is the value.  If there is no `=' sign in
            the parameter the value is the empty string.  The value is as
            described in the get_param() method.
    
            Optional failobj is the object to return if there is no Content-Type
            header.  Optional header is the header to search instead of
            Content-Type.  If unquote is True, the value is unquoted.
            """
            missing = object()
            params = self._get_params_preserve(missing, header)
            if params is missing:
                return failobj
            if unquote:
                return [(k, _unquotevalue(v)) for k, v in params]
            else:
                return params
  
<br>
  
文档中说到“邮件报文是一个简单的对象。它由许多的被称为表头的由冒号分隔的键-值对组成”，这个方法便返回了“键-值”对中的“值”参数，而注释中也说明，当不存在“=”标志时，返回None。除此之外，该模块中还包含了param的set、get、del方法。
  
<br>
### _原文：_ 
> Along the way, Mailman pickles) the message object tree for quick storage to, and reconstruction from, the file system. Pickles are a Python technology for serializing any Python object, including all its subobjects, to a byte stream, and it's perfectly suited to optimizing the handling of email message object trees. Unpickling is deserializing this byte stream back into a live object.。。。。。。
  
### _参考：_ 
  
10.1节的最后提到了Pickle（腌制）技术。简单说：在Python中如果我们有一些对象需要持久性存储，并且不丢失我们这个对象的类型与数据，我们则需要将这些对象进行序列化，序列化之后，需要使用的时候，我们再恢复为原来的数据。序列化的这种过程，我们称其为pickle （腌制）。恢复的过程称为反的pickle。（摘自博客[http://blog.csdn.net/feimengjuan/article/details/50373313](http://blog.csdn.net/feimengjuan/article/details/50373313))
  
  
***
##10.2 邮件列表（The Mailing List）
  
### _原文：_ 
> The mailing list is obviously another core object in the Mailman system, and most of the operations in Mailman are mailing list-centric。。。。。。
  
### _参考：_ 
  
翻看源代码，发现的确有很多类或方法以邮件列表作为参数（Mailing List）。如src\mailman\app\membership.py中：
    
    def add_member(mlist, email, display_name, password, delivery_mode, language,
               role=MemberRole.member):
    
    def delete_member(mlist, email, admin_notif=None, userack=None):
  
可以看到，对于处理邮件列表中的membership的相关方法，显然是需要将邮件列表作为参数的（上文代码中的参数mlist）。而在src\mailman\archiving\mailarchive.py中：
  
    class MailArchive:
        """Public archiver at the Mail-Archive.com.
    
        Messages get archived at http://go.mail-archive.com.
        """
    
        name = 'mail-archive'
    
        @staticmethod
        def list_url(mlist):
            """See `IArchiver`."""
            if mlist.archive_private:
                return None
            return urljoin(config.archiver.mail_archive.base_url,
                           quote(mlist.posting_address))
    
        @staticmethod
        def permalink(mlist, msg):
            """See `IArchiver`."""
        ......
        ......
  
可以看到，与存档相关的模块mailarchive.py，其主要类MailArchive的许多方法也是需要MailingList作为参数的，文中也提到了，“每个邮件列表都有其自己的存档”。
  
<br>
### _原文：_ 
> For these reasons, Mailman 3 stores all of its data in a SQL database. By default SQLite3 is used, though this is easily changed since Mailman 3 uses the Object Relational Mapper called Storm, which supports a wide variety of databases. PostgreSQL support was added with just a few lines of code, and a site administrator can enable it by changing one configuration variable.。。。。。。
  
### _参考：_ 
  
在Mailman 3中，有关数据库的源文件均在src\mailman\database\目录之中，其中包括了base.py、modol.py、postgresql.py、sqlite.py、transaction.py等内容。在base.py中：
  
    class StormBaseDatabase:
        ""The database base class for use with the Storm ORM.
    
        Use this as a base class for your DB-specific derived classes.
        """

        # Tag used to distinguish the database being used.  Override this in base
        # classes.
        TAG = ''
    
        def __init__(self):
            self.url = None
            self.store = None
        。。。。。。
  
可以看出，数据库基类使用了“Storm ORM”（object relationship map），其标记为空的字符串‘’，而文档中提到的SQLite 3与PostgreSQL也均都是实现。
  
SQLite 3:
   
    class SQLiteDatabase(StormBaseDatabase):
        """Database class for SQLite."""
    
        TAG = 'sqlite'
    
        def _database_exists(self, store):
        ......
  
<br>
PostgreSQL:
    
    class PostgreSQLDatabase(StormBaseDatabase):
        """Database class for PostgreSQL."""
    
        TAG = 'postgres'
    
        def _database_exists(self, store):
        ......
  
可以看出，SQLite 3和PostgreSQL均是以StormBaseDatabase类作为基类，通过修改相关属性或扩充一些方法，（如TAG标记分别设置为‘sqlite’和‘postgres’）来实现代表某种特定数据库的类型。在实际使用时，网站管理员可以通过修改一些配置参数来启用某种数据库。
  
###_讨论：_
  
在Mailman 2中，采用mixin类（混入类）来实现多个功能（使用混入类可以实现多继承，可以有效避免“菱形继承”带来的部分问题，如重复继承）。所有mixin属性都需要被pickled和unpickled，而邮件列表的状态均写在文件config.pck之中，这就导致了一些问题。不同进程对该文件的访问需要锁来控制；每个邮件列表通常像个“仓库”，往往需要跨越多个仓库才可以对想要的邮件列表进行操作，这使其效率不高并且有些许不变。而在Mailman 3中，使用了SQL数据库进行数据存储，尤其以邮件列表为主，数据库的使用不仅提高了效率，而且避免了之前的一些问题。（详情请参看文档）
  
  
***
##10.3 Runners
  
### _原文：_ 
> Messages flow through the system by way of a set of independent processes called runners......there are now a few runners which are simply independent, long-running processes that perform a specific task and are managed by a master process; more on that later.When a runner does manage files in a directory, it is called a queue runner......
  
### _参考：_ 
  
Runners是Mailman中一组独立的进程。在一个主进程中管理所有runner，每个runner负责一个具体的相对细小的工作。Queue runners则指的是在目录中管理其文件的那些runners。查阅源代码，src\mailman\core\runners.py  (core中包含了多数核心数据结构的实现模块）:
  
    class Runner:
        intercept_signals = True
    
        def __init__(self, name, slice=None):
            """Create a runner.
    
            :param slice: The slice number for this runner.  This is passed
                directly to the underlying `ISwitchboard` object.  This is ignored
                for runners that don't manage a queue.
            :type slice: int or None
            """
            # Grab the configuration section.
            self.name = name
            section = getattr(config, 'runner.' + name)
            substitutions = config.paths
            substitutions['name'] = name
            self.queue_directory = expand(section.path, substitutions)
            numslices = int(section.instances)
            self.switchboard = Switchboard(
                name, self.queue_directory, slice, numslices, True)
            self.sleep_time = as_timedelta(section.sleep_time)
            # sleep_time is a timedelta; turn it into a float for time.sleep().
            self.sleep_float = (86400 * self.sleep_time.days +
                                self.sleep_time.seconds +
                                self.sleep_time.microseconds / 1.0e6)
            self.max_restarts = int(section.max_restarts)
            self.start = as_boolean(section.start)
            self._stop = False
        ......
        
        def stop(self):
            """See `IRunner`."""
            self._stop = True
    
        def run(self):
            """See `IRunner`."""
            # Start the main loop for this runner.
            try:
                while True:
                    # Once through the loop that processes all the files in the
                    # queue directory.
                    filecnt = self._one_iteration()
                    # Do the periodic work for the subclass.
                    self._do_periodic()
                    # If the stop flag is set, we're done.
                    if self._stop:
                        break
                    # Give the runner an opportunity to snooze for a while, but
                    # pass it the file count so it can decide whether to do more
                    # work now or not.
                    self._snooze(filecnt)
            except KeyboardInterrupt:
                pass
            finally:
                self._clean_up()
      ......
   
<br>
### _解析：_ 
    
上述代码仅摘录了Runner类中的三个方法，分别为初始化方法__init__, stop(self) , run(self) ,但这三个方法也表现出了runners的一些特质。从初始化方法中可以看出，runners中包括了一些相关属性。如
  
* substitutions，初始时为配置的路径；
  
* self.queue_directory，这也体现了文档中的“Each queue runner is responsible for a single directory, i.e., its queue.”，每个队列runner都负责一个单独的目录，也即它自己的runner；
  
* self.switchboard,提供一个接口负责核心数据的入队和出队，每个队列目录都有一个switchboard，因此其存在于每个queue runner中。
  
* self.sleeptime, runner工作时作为一个进程，因此需要进程间的切换，sleeptime决定了进程的睡眠时间。
  
* self.stop, 进程是否暂停的标志。
  
stop（）方法将stop标志置为true，而在run（）方法中执行进程的主循环。可以看到，在进行基本的操作外，stop标志决定了何时推出主循环，而来自键盘的中断信号也可以使其跳过主循环所在的try代码组。
  
<br>
### _原文：_ 
> For example, there is an incoming queue runner with the sole job of accepting (or rejecting) messages from the upstream mail server. There is an outgoing queue runner with the sole job of communicating with the upstream mail server over SMTP in order to send messages out to the final recipients. There's an archiver queue runner, a bounce processing queue runner, a queue runner for forwarding messages to an NNTP server, a runner for composing digests, and several others.......
  
### _参考：_ 
  
在源代码的src\mailman\runners中，实现了很多runner的子类。其中包含了模块archive.py, bounce.py, command.py, digest.py, incoming.py, lmtp.py, nntp.py, outgoing.py, pipeline.py, rest.py, retry.py, virgin.py, 每一个均是runner的扩展。参看文档和源代码可知，每个runner负责一个处理过程，也即实现某个功能。如archive.py 负责归档， incoming.py 负责与上游邮件服务器通信，outgoing.py 负责给最终的收件人发邮件。如pipeline.py:
  
    class PipelineRunner(Runner):
        def _dispose(self, mlist, msg, msgdata):
            # Process the message through the mailing list's pipeline.
            pipeline = (mlist.owner_pipeline
                        if msgdata.get('to_owner', False)
                        else mlist.posting_pipeline)
            process(mlist, msg, msgdata, pipeline)
            # Do not keep this message queued.
            return False
  
可以看出，pipeline作为一个runner进程，拥有__dispose方法，以邮件列表、报文、元数据和自身为参数，通过管道处理报文消息。管道使用了邮件列表提供的管道，且返回false，不再保持这个报文队列。
  
<br>
***
##10.4 The Master Runner
  
### _原文：_ 
> When a child does exit, the master looks at both the exit code and the signal that killed the subprocess. Each runner process installs a number of signal handlers with the following semantics:.......
  
### _参考：_ 
  
在源代码src\mailman\bin\runner.py中，给出了一些有关runner处理过程的方法，包括了信号的加工处理：
  
    def set_signals(loop):
        """Set up the signal handlers.
    
        Signals caught are: SIGTERM, SIGINT, SIGUSR1 and SIGHUP.  The latter is
        used to re-open the log files.  SIGTERM and SIGINT are treated exactly the
        same -- they cause the runner to exit with no restart from the master.
        SIGUSR1 also causes the runner to exit, but the master watcher will
        restart it in that case.
    
        :param loop: A runner instance.
        :type loop: `IRunner`
        """
        def sigterm_handler(signum, frame):
            # Exit the runner cleanly
            loop.stop()
            loop.status = signal.SIGTERM
            log.info('%s runner caught SIGTERM.  Stopping.', loop.name())
        signal.signal(signal.SIGTERM, sigterm_handler)
        def sigint_handler(signum, frame):
            # Exit the runner cleanly
            loop.stop()
            loop.status = signal.SIGINT
            log.info('%s runner caught SIGINT.  Stopping.', loop.name())
        signal.signal(signal.SIGINT, sigint_handler)
        def sigusr1_handler(signum, frame):
            # Exit the runner cleanly
            loop.stop()
            loop.status = signal.SIGUSR1
            log.info('%s runner caught SIGUSR1.  Stopping.', loop.name())
        signal.signal(signal.SIGUSR1, sigusr1_handler)
        # SIGHUP just tells us to rotate our log files.
        def sighup_handler(signum, frame):
            reopen()
            log.info('%s runner caught SIGHUP.  Reopening logs.', loop.name())
        signal.signal(signal.SIGHUP, sighup_handler)
  

### _分析：_
  
上述代码给出了不同信号的加工处理过程。 大体解决过程为，当遇到某种中断信号时，执行特定的信号处理（xxx handler）。先将进程的循环停止（loop.stop()),然后将进程循环的状态修改为特定的信号状态（loop.status = singal.XXXX)，再输出相应的调试信息（log.info('xxxx'))，最后调用具体的执行过程。
  
由文档可知，有一个master主进程控制器所有的runners。master可以根据配置文件fork（）和exec（）所有的runners，并跟踪每个子进程的标识，查看信号及退出代码。master处于一个无限的循环中，当子进程退出时堵塞，退出的信号便是上述提到的那些信号（signal）。master的相关源代码在src\mailman\bin\master.py中：
  
    def main():
        """Main process."""
    
        options = ScriptOptions()
        options.initialize()
        # Acquire the master lock, exiting if we can't.  We'll let the caller
        # handle any clean up or lock breaking.  No `with` statement here because
        # Lock's constructor doesn't support a timeout.
        lock = acquire_lock(options.options.force)
        try:
            with open(config.PID_FILE, 'w') as fp:
                print >> fp, os.getpid()
            loop = Loop(lock, options.options.restartable, options.options.config)
            loop.install_signal_handlers()
            try:
                loop.start_runners(options.options.runners)
                loop.loop()
            finally:
                loop.cleanup()
                os.remove(config.PID_FILE)
        finally:
            lock.unlock()
  
### _分析：_
  
文档中也提到了，为了确保同一时刻仅有一个master运行，master会获得一个全时锁，恰对应代码'lock = acquire_lock(options.options.force)'。然后实例化主循环类Loop，安装所有的信号处理器，'loop.install_signal_handlers()'，在启动相应的runners，并执行主循环过程。
  
    class Loop:
        """Main control loop class."""
        ......

        def install_signal_handlers(self):
            """Install various signals handlers for control from the master."""
            log = logging.getLogger('mailman.runner')
            # Set up our signal handlers.  Also set up a SIGALRM handler to
            # refresh the lock once per day.  The lock lifetime is 1 day + 6 hours
            # so this should be plenty.
            def sigalrm_handler(signum, frame):
                self._lock.refresh()
                signal.alarm(SECONDS_IN_A_DAY)
            signal.signal(signal.SIGALRM, sigalrm_handler)
            signal.alarm(SECONDS_IN_A_DAY)
            # SIGHUP tells the runners to close and reopen their log files.
            def sighup_handler(signum, frame):
                reopen()
                for pid in self._kids:
                    os.kill(pid, signal.SIGHUP)
                log.info('Master watcher caught SIGHUP.  Re-opening log files.')
            signal.signal(signal.SIGHUP, sighup_handler)
            # SIGUSR1 is used by 'mailman restart'.
            def sigusr1_handler(signum, frame):
                for pid in self._kids:
                    os.kill(pid, signal.SIGUSR1)
                log.info('Master watcher caught SIGUSR1.  Exiting.')
            signal.signal(signal.SIGUSR1, sigusr1_handler)
            # SIGTERM is what init will kill this process with when changing run
            # levels.  It's also the signal 'bin/mailman stop' uses.
            def sigterm_handler(signum, frame):
                for pid in self._kids:
                    os.kill(pid, signal.SIGTERM)
                log.info('Master watcher caught SIGTERM.  Exiting.')
            signal.signal(signal.SIGTERM, sigterm_handler)
            # SIGINT is what control-C gives.
            def sigint_handler(signum, frame):
                for pid in self._kids:
                    os.kill(pid, signal.SIGINT)
                log.info('Master watcher caught SIGINT.  Restarting.')
            signal.signal(signal.SIGINT, sigint_handler)


### _分析：_
  
在Loop中定义了各种信号处理的安装方法。注释中提到“ # refresh the lock once per day.  The lock lifetime is 1 day + 6 hours”，由于锁的生命周期比唤醒的间隔时间长，所以在正常情况下锁应该永远不会因超时而破坏Mailman。在Loop中，各个信号的处理稍有不同（具体内容在signal中区分），如sighup_handler，其中包含了reopen（），即告诉了master需要重新打开日志文件，便于在轮换日志时使用。
  
### _原文：_ 
> In Mailman 3, the real command line interface for the master process is in the bin/mailman script, a kind of meta-script that contains a number of subcommands, in a style made popular by programs like Subversion.。。。。。。
  
### _参考：_ 
  
为了便于脚本的运行，Mailman 3提供了许多针对各种命令的元脚本，详细内容在源代码src\mailman\bin\mailman.py中，其中定义了相应的main（）方法：
  
    def main():
        """bin/mailman"""
        # Create the basic parser and add all globally common options.
        parser = argparse.ArgumentParser(
            description=_("""\
            The GNU Mailman mailing list management system
            Copyright 1998-2012 by the Free Software Foundation, Inc.
            http://www.list.org
            """),
            formatter_class=argparse.RawDescriptionHelpFormatter)
        parser.add_argument(
            '-v', '--version',
            action='version', version=MAILMAN_VERSION_FULL,
            help=_('Print this version string and exit'))
        parser.add_argument(
            '-C', '--config',
            help=_("""\
            Configuration file to use.  If not given, the environment variable
            MAILMAN_CONFIG_FILE is consulted and used if set.  If neither are
            given, a default configuration file is loaded."""))
       ......
  
### _分析：_
  
在main（）中创建了语法分析器parser，在parser中添加相应的参数，如“-v”代表程序版本，“-c”代表配置情况。根据提供的子命令，可以方便地启动、暂停、重启master和其子进程。当用户不知道存在哪些子命令时，输入“--help”便会以字母表的顺序显示所有的子命令。
（# --help should display the subcommands by alphabetical order, except that 'mailman help' should be first.）
  
  
***
##10.5 规则、环节和链   （Rules, Links, and Chains）
  
![示例图](https://camo.githubusercontent.com/c4de36cb554ed92a306d2b050bbd357fba9d5fe7/687474703a2f2f616f7361626f6f6b2e6f72672f696d616765732f6d61696c6d616e2f636861696e732e706e67)
  
参看源代码，link与chain的基类定义均在src\mailman\chains\base.py中：
  
    class Link:
        """A chain link."""
    
        def __init__(self, rule, action=None, chain=None, function=None):
            self.rule = rule
            self.action = (LinkAction.defer if action is None else action)
            self.chain = chain
            self.function = function
    
        def __repr__(self):
            message = '<Link "if {0.rule.name} then {0.action} '
            if self.chain is None and self.function is not None:
                message += '{0.function}()'
            elif self.chain is not None and self.function is None:
                message += '{0.chain.name}'
            elif self.chain is None and self.function is None:
                pass
            else:
                message += '{0.chain.name} {0.function}()'
            message += '">'
            return message.format(self)
  
### _分析：_ 
  
可以看出，Link的初始化伴随着确定相应的动作、函数、链和规则。link构成chain。当与之相关的规则匹配时，执行相应动作并link到一个新的部分；当规则不匹配时，又会执行其他的动作，并link到另一个部分。如上图显示，来自LMTP runner的输入报文，当规则匹配时，实心箭头指示消息流，而在规则不匹配时，点线箭头指示消息流。在__repr__方法中，根据链和函数的对应情况，对message报文的格式进行修改。
  
    class Chain:
        """Generic chain base class."""
    
        def __init__(self, name, description):
            assert name not in config.chains, (
                'Duplicate chain name: {0}'.format(name))
            self.name = name
            self.description = description
            self._links = []
    
        def append_link(self, link):
            """See `IMutableChain`."""
            self._links.append(link)
    
        def flush(self):
            """See `IMutableChain`."""
            self._links = []
    
        def get_links(self, mlist, msg, msgdata):
            """See `IChain`."""
            return iter(ChainIterator(self))
    
        def get_iterator(self):
            """Return an iterator over the links."""
            # We do it this way in order to preserve a separation of interfaces,
            # and allows .get_links() to be overridden.
            for link in self._links:
                yield link
  
### _分析：_ 
  
上述代码是Chain的基类，可以看出每个Chain对象都包含了名字、描述以及一个links[]链表，这也代表了每个chain都由多个link组成。方法append_link()可以向该链中添加link；flush（）可以使内置的link清空；get_links()可以获得link的迭代器，便于对每个link进行操作。关于rule的代码在src\mailman\rules\中。
  
文档中对上面的图进行了简单解释，说到“虚线箭头的转换是无条件的，不管是否匹配”。其实，这在代码中便是确定的返回值。当返回值需要进行计算时，true与false的两种结果就可以分别代表规则的匹配和不匹配，也即图中的“实线”转换和“点实线”转换；当返回值为一个确定值时，便是代表无条件的转换，也即“虚线”转换。
  
如图中规则any和truth，其源代码：
  
    class Any:
        """Look for any previous rule match."""

        name = 'any'
        description = _('Look for any previous rule hit.')
        record = False
    
        def check(self, mlist, msg, msgdata):
            """See `IRule`."""
            return len(msgdata.get('rule_hits', [])) > 0
  
<br>

    class Truth:
        """Look for any previous rule match."""
    
        name = 'truth'
        description = _('A rule which always matches.')
        record = False
    
        def check(self, mlist, msg, msgdata):
            """See `IRule`."""
            return True
  
### _分析：_
  
any规则在图中有两种跳转，规则匹配时跳转到moderation，不匹配时跳转到truth，因此其check方法的返回值为表达式“len(msgdata.get('rule_hits', [])) > 0”；truth规则在图中仅有一种无条件的跳转，因此其check方法的返回值即为确定的表达式“True”，正如其名字“真理”所示，作为最后一个环节任何到达这里的消息都被允许发布到邮件列表，因此它无条件地将邮件移到“接受”链。
  
  
***
##10.6   Handlers 和 Pipelines
  
![示例图](https://camo.githubusercontent.com/2536f0fb7df8b44e15f03b0b2308027fb11f0df2/687474703a2f2f616f7361626f6f6b2e6f72672f696d616765732f6d61696c6d616e2f706970656c696e652e706e67)
  
### _讨论：_
  
报文经过了链和规则后，有些会进入“accept chain”，然后进入pipeline queue（详情请见10.5中的示例图），这些邮件是最终需要发送的邮件。但这些邮件不能直接发送的，需要被加工处理，才能最终交付给收件人。这些加工过程便用到了handlers和pipelines。与rules不同的是，handlers的顺序并不十分重要，报文往往需要流过管道中的所有handlers。有关handlers的源代码在src\mailman\handlers\中，如to_digest.py:
  
    class ToDigest:
        """Add the message to the digest, possibly sending it."""

        name = 'to-digest'
        description = _('Add the message to the digest, possibly sending it.')
    
        def process(self, mlist, msg, msgdata):
            """See `IHandler`."""
            # Short circuit for non-digestable messages.
            if not mlist.digestable or msgdata.get('isdigest'):
                return
            # Open the mailbox that will be used to collect the current digest.
            mailbox_path = os.path.join(mlist.data_path, 'digest.mmdf')
            # Lock the mailbox and append the message.
            with Mailbox(mailbox_path, create=True) as mbox:
                mbox.add(msg)
            size = os.path.getsize(mailbox_path)
            if size >= mlist.digest_size_threshold * 1024.0:
                # The digest is ready to send.  Because we don't want to hold up
                # this process with crafting the digest, we're going to move the
                # digest file to a safe place, then craft a fake message for the
                # DigestRunner as a trigger for it to build and send the digest.
                mailbox_dest = os.path.join(
                    mlist.data_path,
                    'digest.{0.volume}.{0.next_digest_number}.mmdf'.format(mlist))
                volume = mlist.volume
                digest_number = mlist.next_digest_number
                bump_digest_number_and_volume(mlist)
                os.rename(mailbox_path, mailbox_dest)
                config.switchboards['digest'].enqueue(
                    Message(),
                    listname=mlist.fqdn_listname,
                    digest_path=mailbox_dest,
                    volume=volume,
                    digest_number=digest_number)
              ......
  
### _分析：_ 
  
ToDigest这个handler的作用便是将一个报文添加到摘要队列之中，便于提供消息的摘要副本。其处理过程如下：首先检查邮件列表是否是可摘要的（digestable）或者其元数据中是否有‘isdigest’项，若其不可摘要或已经被摘要过（含有'isdigest'）时，直接返回，结束处理过程。稍后打开邮箱，将其锁定并加入相应报文，通过比较size的大小检查digest摘要是否已经被发送。最后在config.switchboard['sdigest']中将该项入队。有一些handler与之类似，如toArchive:
  
    class ToArchive:
        """Add the message to the archives."""
        ......
        def process(self, mlist, msg, msgdata):
            """See `IHandler`."""
            # Short circuits.
            if msgdata.get('isdigest') or not mlist.archive:
                return
            if 'x-no-archive' in msg or msg.get('x-archive', '').lower() == 'no':
                return
            # Send the message to the archiver queue.
            config.switchboards['archive'].enqueue(msg, msgdata)
  
### _分析：_ 
  
可以看出，ToArchive的代码与ToDigest比较相似，具体的处理过程也是先检查该报文是否可归档、并且是否已经归档，并有一些具体的检查方式。最后都是'config.switchboards['archive'].enqueue(......)'，在config的switchboards['archive']将该项入队，也即将报文发送至归档队列。config的switchboards[]列表包含了具体的入队对象，‘digest’项负责摘要；‘archive’项负责归档；‘out’项负责将消息发送至输出队列；‘nntp’项负责将消息发送至输出消息队列。详情请参看同目录下的to_outgoing.py和to_usenet.py。有关pipeline的内容上文有简单介绍，在这不再多述。
  
  
***
##10.7   VERP  && 10.8 REST
  
VERP（Variable Envelope Return Path），是一种使邮件列表明确收件人地址的技术。具体的源代码位置在src\mailman\mta\verp.py:
  
    class VERPMixin:
        def _get_sender(self, mlist, msg, msgdata):
            """Return the recipient's address VERP encoded in the sender.
    
            :param mlist: The mailing list being delivered to.
            :type mlist: `IMailingList`
            :param msg: The original message being delivered.
            :type msg: `Message`
            :param msgdata: Additional message metadata for this delivery.
            :type msgdata: dictionary
            """
            sender = super(VERPMixin, self)._get_sender(mlist, msg, msgdata)
            if msgdata.get('verp', False):
                log.debug('VERPing %s', msg.get('message-id'))
                recipient = msgdata['recipient']
                sender_mailbox, sender_domain = split_email(sender)
                # Encode the recipient's address for VERP.
                recipient_mailbox, recipient_domain = split_email(recipient)
                if recipient_domain is None:
                    log.info('Skipping VERP delivery to unqual recip: %s',
                             recipient)
                    return sender
                return '{0}@{1}'.format(
                    expand(config.mta.verp_format, dict(
                        bounces=sender_mailbox,
                        local=recipient_mailbox,
                        domain=DOT.join(recipient_domain))),
                    DOT.join(sender_domain))
            else:
                return sender
          ......
  
### _分析：_ 
  
最终的目的是获取收件人的地址，如果要发送的报文的元数据中没有verp项，则建立收件人的元数据列表，并为VERP编码收件人的相应地址。如果收件人的域名是无效的，则无法发送报文，输出调试信息。最终返回verp格式的编码，其中涵盖了发送人的邮箱、收件人的邮箱以及收件人的域名。
  
  
### _原文：_ 
  
> Mailman 3 has adopted the Representational State Transfer (REST) model for external administrative control. REST is based on HTTP, and Mailman's default object representation is JSON. These protocols are ubiquitous and well-supported in a large variety of programming languages and environments, making it fairly easy to integrate Mailman with third party systems.。。。。。。
  
### _参考：_
  
REST即表述性状态传递（英文：Representational State Transfer，简称REST）是Roy Fielding博士在2000年他的博士论文中提出来的一种软件架构风格。它是一种针对网络应用的设计和开发方式，可以降低开发的复杂性，提高系统的可伸缩性。REST 定义了一组体系架构原则，您可以根据这些原则设计以系统资源为中心的 Web 服务，包括使用不同语言编写的客户端如何通过 HTTP 处理和传输资源状态。 如果考虑使用它的 Web 服务的数量，REST 近年来已经成为最主要的 Web 服务设计模式。 事实上，REST 对 Web 的影响非常大，由于其使用相当方便，已经普遍地取代了基于 SOAP 和 WSDL 的接口设计。（摘自百度百科[地址](http://baike.baidu.com/link?url=vwt4hyTKEkx6_8CIVqCNWbhwHBYeoUrHb8ciaVGH9UsUwz38b7wimiSTkTxodSCr7ts_ElrLW7cxS8dnHVzHIo61MROdyi0OA9rGcEfdtBW))
  
rest相关的代码在src\mailman\rest\目录之中。（ps：具体内容请参看文档和源代码，老实说，这两节的内容其实我也不太明白。）
  

***
##10.9 国际化  （Internationalization）
  
参看src\mailman\interfaces\languages.py:
  
    class ILanguageManager(Interface):

        def add(code, charset, description):

        codes = Attribute('An iterator over all known codes.')

        languages = Attribute('An iterator of all the languages.')

        def __getitem__(code):

        def get(code, default=None):

        def __contains__(code):

        def clear():
  
### _分析：_ 
  
这是一个语言管理的接口实现，仅包含方法与属性的声明。可以看出，最基本的add（......)方法，可以加入某种编码、字符集合相关描述，字符集可以使ascII、utf-8等，而描述可以是任何一种语言，最终该方法会返回一个语言对象。get（）方法可以返回相关语言的2字母语言代码，而clear（）方法可以移除所有的语言代码映射。
  
除了语言，与国际化有关的代码实现在src\mailman\core\i18n.py中：
  
    def ctime(date):
        """Translate a ctime.
    
        daysofweek = [
            _('Mon'), _('Tue'), _('Wed'), _('Thu'),
            _('Fri'), _('Sat'), _('Sun')
            ]
        months = [
            '',
            _('Jan'), _('Feb'), _('Mar'), _('Apr'), _('May'), _('Jun'),
            _('Jul'), _('Aug'), _('Sep'), _('Oct'), _('Nov'), _('Dec')
            ]

        tzname = _('Server Local Time')
        ......
        return _('$wday $mon $day $hh:$mm:$ss $tzname $year')
  
可以看到，ctime方法中定义了一些国际通用的“星期”和“月份”标识，该方法最后会返回标准的时间格式' _('$wday $mon $day $hh:$mm:$ss $tzname $year')'以便于国际通用。
  
  
***
##10.10 已学习课程 （Lessons Learned）
  
### _原文：_ 
  
> Use test driven development (TDD). ...... Remember the mantra: untested code is broken code.
  
### _讨论：_
  
测试驱动开发TDD，指先编写测试代码，再开发软件，通过测试推动软件开发的全过程。对软件开发的不同阶段，应思考如何进行测试。下图的V测试模型是一个很好的示例：
  
![V测试模型](http://www.ibm.com/developerworks/cn/linux/l-tdd/images/V.jpg)
  
测试驱动开发本来源于极限编程，是一种能够快速满足客户需求、通过测试用例的方式。但它的思想是可以用来使用在任何软件开发过程的。如今，软件的开发对于测试的重视程度越来越高，从单元测试，到集成测试，到系统测试，再到验收测试，每一个阶段都有不同规模的测试与之匹配。针对不同软件功能，还有负载测试、压力测试、穿越测试等不同内容。“未测试的代码就是断码”，没有进行过测试的软件同样是不能交付的，而软件测试同时也是软件质量保障的重要手段。TDD使开发人员预先明确了测试的内容，将程序的功能与相应的测试用例相结合，这种目的明确的编程方式可以有效地提高效率，也为软件的重构提供了一定的基础。
  
  

***
  
####上述内容便是我的阅读报告与笔记的全部内容，感谢您的阅读。


  