[参考](https://blog.csdn.net/m00102981/article/details/108997211)

<div class="blog-content-box">
    <div class="article-header-box">
        <div class="article-header">
            <div class="article-title-box">
                <h1 class="title-article" id="articleContentId">mac下ssh连接docker的方法</h1>
            </div>
            <div class="article-info-box">
                <div class="article-bar-top">
                    <img class="article-type-img" src="https://csdnimg.cn/release/blogv2/dist/pc/img/original.png" alt="">
                    <div class="bar-content">
                    <a class="follow-nickName" href="https://me.csdn.net/m00102981" target="_blank" rel="noopener">终身幼儿园</a>
                    <span class="time">2020-10-10 14:58:16</span>
                    <img class="article-read-img article-heard-img" src="https://csdnimg.cn/release/blogv2/dist/pc/img/articleReadEyes.png" alt="">
                    <span class="read-count">34</span>
                    <a id="blog_detail_zk_collection" class="un-collection" data-report-click="{&quot;mod&quot;:&quot;popu_823&quot;,&quot;spm&quot;:&quot;1001.2101.3001.4232&quot;,&quot;ab&quot;:&quot;new&quot;}">
                        <img class="article-collect-img article-heard-img un-collect-status" style="display:inline-block" src="https://csdnimg.cn/release/blogv2/dist/pc/img/tobarCollect.png" alt="">
                        <img class="article-collect-img article-heard-img collect-status" style="display:none" src="https://csdnimg.cn/release/blogv2/dist/pc/img/tobarCollectionActive.png" alt="">
                        <span class="name">收藏</span>
                        <span class="get-collection">
                        </span>
                    </a>
                    </div>
                </div>
                <div class="blog-tags-box">
                    <div class="tags-box artic-tag-box">
                    </div>
                </div>
                <div class="up-time" style="left: 117.891px; display: none;"><span>最后发布:2020-10-10 14:58:16</span><span>首次发布:2020-10-10 14:58:16</span></div>
                <div class="slide-content-box">
                    <div class="article-copyright">
                        <div class="creativecommons">
                            版权声明：本文为博主原创文章，遵循<a href="http://creativecommons.org/licenses/by-sa/4.0/" target="_blank" rel="noopener"> CC 4.0 BY-SA </a>版权协议，转载请附上原文出处链接和本声明。
                        </div>
                        <div class="article-source-link">
                            本文链接：<a href="https://blog.csdn.net/m00102981/article/details/108997211" target="_blank">https://blog.csdn.net/m00102981/article/details/108997211</a>
                        </div>
                    </div>
                </div>
                <div class="operating">
                    <a class="href-article-edit slide-toggle">版权</a>
                </div>
            </div>
        </div>
    </div>
    <article class="baidu_pl">
        <div id="article_content" class="article_content clearfix">
        <link rel="stylesheet" href="https://csdnimg.cn/release/blogv2/dist/mdeditor/css/editerView/ck_htmledit_views-b5506197d8.css">
                <div id="content_views" class="markdown_views prism-atom-one-light">
                    <svg xmlns="http://www.w3.org/2000/svg" style="display: none;">
                        <path stroke-linecap="round" d="M5,0 0,2.5 5,5z" id="raphael-marker-block" style="-webkit-tap-highlight-color: rgba(0, 0, 0, 0);"></path>
                    </svg>
                    <h3 id="1、进入docker中的linux需要安装ssh服务"><a name="t0"></a><a name="t0"></a>1、进入docker中的linux需要安装ssh服务</h3> 
<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">apt-get update
apt-get install openssh-server openssh-client<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li></ul></pre>
<h3 id="2、设置docker的root登录权限为yes"><a name="t1"></a><a name="t1"></a>2、设置docker的root登录权限为yes</h3> 
<p>修改/etc/ssh/sshd_config文件，找到PermitRootLogin，参数修改为yes</p> 
<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">vim /etc/ssh/sshd_config<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""></ul></pre>
<h3 id="3、修改docker的root密码"><a name="t2"></a><a name="t2"></a>3、修改docker的root密码</h3> 
<p>使用passwd root命令修改root登录密码</p> 
<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">passwd root<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""></ul></pre>
<h3 id="4、确认docker中密匙是否存在，没有则需要创建"><a name="t3"></a><a name="t3"></a>4、确认docker中密匙是否存在，没有则需要创建</h3> 
<p><strong>如下是不存在密匙</strong></p> 
<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">root@c223a9d1c7a0:/home# ll /etc/ssh
total 560
drwxr-xr-x 1 root root   4096 Oct 10 03:29 ./
drwxr-xr-x 1 root root   4096 Oct 10 03:32 ../
-rw-r--r-- 1 root root 553122 Feb 10  2018 moduli
-rw-r--r-- 1 root root   1580 Feb 10  2018 ssh_config
-rw-r--r-- 1 root root   3800 Oct 10 03:29 sshd_config<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""><li style="color: rgb(153, 153, 153);">1</li><li style="color: rgb(153, 153, 153);">2</li><li style="color: rgb(153, 153, 153);">3</li><li style="color: rgb(153, 153, 153);">4</li><li style="color: rgb(153, 153, 153);">5</li><li style="color: rgb(153, 153, 153);">6</li></ul></pre>
<p><strong>生成主机密匙（执行如下命令时可以一路回车）：</strong></p> 
<ol><li>生成rsa_key (-t表示生成的密钥所使用的加密类型；-f项后接要生成的密钥文件名)<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">ssh-keygen -t rsa -f /etc/ssh/ssh_host_rsa_key<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""></ul></pre></li><li>生成ecdsa_key<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">ssh-keygen -t ecdsa -f /etc/ssh/ssh_host_ecdsa_key<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""></ul></pre></li><li>生成ed25519_key。<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">ssh-keygen -t ed25519 -f /etc/ssh/ssh_host_ed25519_key<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""></ul></pre></li></ol> 
<h3 id="5、退出容器"><a name="t4"></a><a name="t4"></a>5、退出容器</h3> 
<p>exit命令退出容器</p> 
<h3 id="6、提交这个container为一个新的image"><a name="t5"></a><a name="t5"></a>6、提交这个container为一个新的image</h3> 
<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">docker commit &lt;要保存的容器名称&gt; &lt;保存为“镜像名称”&gt;<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""></ul></pre>
<h3 id="7、使用新的镜像启动一个指定了ip映射的新容器"><a name="t6"></a><a name="t6"></a>7、使用新的镜像启动一个指定了ip映射的新容器</h3> 
<p>把容器的22端口映射到虚拟机的8122端口</p> 
<pre class="prettyprint"><code class="has-numbering" onclick="mdcp.signin(event)" style="position: unset;">docker run --name &lt;容器名称&gt; -i -t -p 8122:22 &lt;镜像ID&gt; /usr/sbin/sshd -D<div class="hljs-button signin" data-title="登录后复制" data-report-click="{&quot;spm&quot;:&quot;1001.2101.3001.4259&quot;}"></div></code><ul class="pre-numbering" style=""></ul></pre>
<h3 id="8、在主机ssh登录docker"><a name="t7"></a><a name="t7"></a>8、在主机ssh登录docker</h3> 
<p>ssh root@localhost -p 8122</p> 
<blockquote> 
 <p>终身学习！</p> 
</blockquote>
                </div><div><div></div></div>
                <link href="https://csdnimg.cn/release/blogv2/dist/mdeditor/css/editerView/markdown_views-10218d227c.css" rel="stylesheet">
                <link href="https://csdnimg.cn/release/blogv2/dist/mdeditor/css/style-6aa8c38f9a.css" rel="stylesheet">
        </div>
    </article>
</div>