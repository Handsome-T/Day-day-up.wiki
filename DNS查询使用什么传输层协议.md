<div class="article-inner">
    
      <input type="hidden" class="isFancy">
    
    
      <header class="article-header">
        
  
    <h1 class="article-title" itemprop="name">
      什么情况下DNS会使用TCP传输协议？
    </h1>
  

      </header>
      
      <div class="article-info article-info-post">
        
	<div class="article-tag tagcloud">
		<ul class="article-tag-list"><li class="article-tag-list-item"><a class="color4" href="/tags/DNS/" style="font-size: 12px;">DNS</a></li><li class="article-tag-list-item"><a class="color4" href="/tags/TCP/" style="font-size: 12px;">TCP</a></li><li class="article-tag-list-item"><a class="color4" href="/tags/UDP/" style="font-size: 12px;">UDP</a></li><li class="article-tag-list-item"><a class="color3" href="/tags/协议/" style="font-size: 12px;">协议</a></li></ul>
	</div>

        
	<div class="article-category tagcloud">
	<a class="color5" href="/categories/知识探索/" style="font-size: 12px;">知识探索</a>
	</div>


        <div class="clearfix"></div>
      </div>
      
    
    <div class="article-entry" itemprop="articleBody">
      
          
        <p>我们知道， DNS 是同时占用 UDP 和 TCP 的 53 端口传输数据的，这种单个应用协议同时使用两种传输协议的情况，在 TCP/IP 栈中也算是个异类。</p>
<p>当我们在使用 tcpdump 、 WireShark 等抓包工具分析时，会发现几乎所有的 DNS 应用都是在使用 UDP 传输。</p>
<p><a href="https://pek3b.qingstor.com/imephen/20190426154104.png" title="DNS查询使用UDP协议传输" rel="fancy-group" class="fancy-ctn fancybox"><img src="https://pek3b.qingstor.com/imephen/20190426154104.png" title="DNS查询使用UDP协议传输"></a></p>
<p>那么，为什么 DNS 还要占用 TCP 的端口，到底什么情况下才会用到 TCP 呢？</p>
<a id="more"></a>
<hr>
<h2 id="一点基础知识"><a href="#一点基础知识" class="headerlink" title="一点基础知识"></a>一点基础知识</h2><p>TCP 全称 Transmission Control Protocol （传输控制协议）， UDP 全称 User Data Protocol （用户数据报协议），它们都是 OSI 七层模型中的传输层协议。灰姑娘大学时是网络工程专业的学渣，虽没学到个啥，但好巧不巧，就记得某些考题逢考必有。比如：</p>
<h3 id="TCP-和-UDP-的区别"><a href="#TCP-和-UDP-的区别" class="headerlink" title="TCP 和 UDP 的区别"></a>TCP 和 UDP 的区别</h3><table>
<thead>
<tr>
<th>特性</th>
<th>TCP</th>
<th>UDP</th>
</tr>
</thead>
<tbody>
<tr>
<td>连接性</td>
<td>三次握手</td>
<td>不需要建立连接</td>
</tr>
<tr>
<td>可靠性</td>
<td>可靠，丢包会自动重传</td>
<td>不可靠</td>
</tr>
<tr>
<td>有序性</td>
<td>会对传输乱序的消息重新排列</td>
<td>可能乱序</td>
</tr>
<tr>
<td>传输速度</td>
<td>慢，因为要建立连接并保证可靠和有序</td>
<td>快</td>
</tr>
<tr>
<td>传输及控制</td>
<td>通过字节流传输，无界，有拥塞控制机制（慢开始、拥塞避免、快重传、快恢复）</td>
<td>数据包都是单独的，有界，不作拥塞控制</td>
</tr>
<tr>
<td>资源消耗</td>
<td>需要更多资源以传递更多信息，包头比较大（需要20字节）</td>
<td>头部只需8个字节</td>
</tr>
</tbody>
</table>
<p>通过上述区别，我们不难看出， TCP 主要应用在对可靠性比较高的场合，比如 Telnet 、 FTP 等；而 UDP 主要应用于实时性较高的场合，例如即时聊天。</p>
<h2 id="DNS-查询用的传输协议"><a href="#DNS-查询用的传输协议" class="headerlink" title="DNS 查询用的传输协议"></a>DNS 查询用的传输协议</h2><p>前面提到，一般我们看到的绝大多数 DNS 查询是用的 UDP 传输。</p>
<h3 id="域名解析时大多使用-UDP-协议"><a href="#域名解析时大多使用-UDP-协议" class="headerlink" title="域名解析时大多使用 UDP 协议"></a>域名解析时大多使用 UDP 协议</h3><p>客户端在请求一个域名的解析结果时，实际上需要经过重重 DNS 查询。（对 DNS 不太了解的童鞋可以先学下这个：<a href="https://www.cloudxns.net/Support/detail/id/737.html" target="_blank" rel="noopener">从理论到实践，全方位认识DNS（理论篇）</a>）</p>
<p>一方面，要保证用户端的快速响应， TCP 的三次握手则过于繁冗；另一方面， DNS 解析查询即使出现异常，网民用户大不了重新申请一次查询，因而对可靠性的要求并没有那么高。</p>
<p>所以日常的域名解析需求使用 UDP 传输即可。</p>
<h3 id="具备特殊要求的域名解析使用-TCP-协议"><a href="#具备特殊要求的域名解析使用-TCP-协议" class="headerlink" title="具备特殊要求的域名解析使用 TCP 协议"></a>具备特殊要求的域名解析使用 TCP 协议</h3><p>由于UDP是按照数据包来传输的，整个包最大只能 512 字节。一般正常情况下，用来 DNS 查询是绰绰有余的。但当解析配置过于复杂，或者记录值过长（如： TXT 、 RRSIG 记录）使得 UDP 无法承载的情况下，就有必要转换 TCP 查询。</p>
<p>由于基于 TCP 的域名解析非常少见，大多数域名厂商是不支持的， <a href="https://www.cloudxns.net" target="_blank" rel="noopener">CloudXNS</a> 也不例外。然而同域名同主机同线路的同类型解析将会封装到一个 UDP 包传输，如果内容过多（超过 512 字节），该数据包可能会承载不下。</p>
<p>这也是为什么 CloudXNS 中即使 A 、 TXT 、 MX 等类型记录尽管不与自身互斥，我们仍然会对同域名下同一主机同一线路限制解析记录条数的原因。</p>
<p>当然，国外的一些域名解析商这方面可能比我们严谨些，还是有一部分厂家是支持当数据过长时转用 TCP 传输的。比如：<a href="https://dns.he.net" target="_blank" rel="noopener">He.Net</a></p>
<blockquote>
<p>我们来做个测试：</p>
</blockquote>
<ol>
<li>将<code>chinatesters.com</code>配置一个子域名<code>test</code>， NS 指向 He.net 的域名服务器。如图所示：<br><a href="https://pek3b.qingstor.com/imephen/20190426154445.png" title="子域 DNS 配置" rel="fancy-group" class="fancy-ctn fancybox"><img src="https://pek3b.qingstor.com/imephen/20190426154445.png" title="子域 DNS 配置"></a></li>
<li>将<code>test.chinatesters.com</code>添加到 He.net 的域名控制面板，并添加一条 TXT 记录，值为<code>11111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111101111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111110111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111</code>（长度： 768 ）。如下图：<br><a href="https://pek3b.qingstor.com/imephen/20190426154534.png" title="超长 TXT 记录配置" rel="fancy-group" class="fancy-ctn fancybox"><img src="https://pek3b.qingstor.com/imephen/20190426154534.png" title="超长 TXT 记录配置"></a></li>
<li>配置生效后，使用<code>tcpdump</code>跟踪本地网卡的 53 端口，同时新开窗口用<code>dig</code>命令直接向<code>ns1.he.net</code>请求查询该 TXT 记录。</li>
</ol>
<p><em>DNS 查询记录：</em></p>
<figure class="highlight plain"><table><tbody><tr><td class="gutter"><pre><span class="line">1</span><br><span class="line">2</span><br><span class="line">3</span><br><span class="line">4</span><br><span class="line">5</span><br><span class="line">6</span><br><span class="line">7</span><br><span class="line">8</span><br><span class="line">9</span><br><span class="line">10</span><br><span class="line">11</span><br><span class="line">12</span><br><span class="line">13</span><br><span class="line">14</span><br><span class="line">15</span><br><span class="line">16</span><br><span class="line">17</span><br><span class="line">18</span><br><span class="line">19</span><br><span class="line">20</span><br></pre></td><td class="code"><pre><span class="line">#dig aaaaaaaaaa.test.chinatesters.com TXT @ns1.he.net</span><br><span class="line">;; Truncated, retrying in TCP mode.</span><br><span class="line"></span><br><span class="line">; &lt;&lt;&gt;&gt; DiG 9.8.2rc1-RedHat-9.8.2-0.47.rc1.el6 &lt;&lt;&gt;&gt; aaaaaaaaaa.test.chinatesters.com TXT @ns1.he.net</span><br><span class="line">;; global options: +cmd</span><br><span class="line">;; Got answer:</span><br><span class="line">;; -&gt;&gt;HEADER&lt;&lt;- opcode: QUERY, status: NOERROR, id: 56555</span><br><span class="line">;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0</span><br><span class="line">;; WARNING: recursion requested but not available</span><br><span class="line"></span><br><span class="line">;; QUESTION SECTION:</span><br><span class="line">;aaaaaaaaaa.test.chinatesters.com. IN	TXT</span><br><span class="line"></span><br><span class="line">;; ANSWER SECTION:</span><br><span class="line">aaaaaaaaaa.test.chinatesters.com. 300 IN TXT	"111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111" "011111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111" "101111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111" "11"</span><br><span class="line"></span><br><span class="line">;; Query time: 221 msec</span><br><span class="line">;; SERVER: 216.218.130.2#53(216.218.130.2)</span><br><span class="line">;; WHEN: Tue Jul 18 13:58:50 2017</span><br><span class="line">;; MSG SIZE  rcvd: 833</span><br></pre></td></tr></tbody></table></figure>
<p><em>tcpdump 网卡跟踪记录：</em></p>
<p><a href="https://pek3b.qingstor.com/imephen/20190426154616.png" title="tcpdump 网卡跟踪" rel="fancy-group" class="fancy-ctn fancybox"><img src="https://pek3b.qingstor.com/imephen/20190426154616.png" title="tcpdump 网卡跟踪"></a></p>
<p>查询记录结果的第一句便提示了<code>Truncated, retrying in TCP mode.</code>，表示启用了 TCP 协议查询。</p>
<p>网卡抓包也展示了<code>seq</code>、<code>ack</code>等 TCP 协议中的三次握手过程，最后返回了域名<code>aaaaaaaaaa.test.chinatesters.com.</code>的 TXT 记录值。</p>
<p>事实上，根据 <a href="https://tools.ietf.org/html/rfc1035" target="_blank" rel="noopener">RFC 1035</a> 章节 4.2 ，<strong>DNS 解析查询优先使用 UDP ，当 UDP 完成不了的情况下，则转换 TCP 查询</strong>。上述展示的就是这样的实例。</p>
<p>当看完 RFC 的这一章节，我们会发现，基于 TCP 协议的 DNS 应用还有一个更重要的作用。</p>
<h2 id="DNS-区域传送（zone-transfer）"><a href="#DNS-区域传送（zone-transfer）" class="headerlink" title="DNS 区域传送（zone-transfer）"></a>DNS 区域传送（zone-transfer）</h2><p>由于 DNS 服务器作为互联网基础设施，一般都会分布式的设置多台冗余备份，各个域名的配置在多个服务器之间的同步过程便被称之为区域传送。我在过去的文章《<a href="/2016/dotkp-zone-dns-remove/">隔壁粗事了！朝鲜顶级域.kp域名DNS数据配置可被转移</a>》中提到过“区域传送”的概念，不太了解的童鞋可先查看下。</p>
<p>区域传送时，辅域名服务器将向主服务器拉取数据。该数据同步传送的量往往比较大且不容有失，该操作没有较高的时效性要求只需要隔段时间定时执行一遍即可。所以<strong>必须采用可靠性高的 TCP 传输协议</strong>。</p>
<p>CloudXNS 的 NS 服务器间的区域同步技术是公司自研的一套机制，虽然亦是使用的 TCP 传输，但由于专利技术保密，不便提供示例。下次咱们大概可以在搭建一套开源的 DNS 服务器的折腾过程中再引申下关于区域传送时应用 TCP 协议的知识。</p>
<h2 id="参考资料"><a href="#参考资料" class="headerlink" title="参考资料"></a>参考资料</h2><ol>
<li>《计算机网络（第五版）》.谢希仁</li>
<li><a href="https://tools.ietf.org/html/rfc1034" target="_blank" rel="noopener">RFC 1034</a></li>
<li><a href="https://tools.ietf.org/html/rfc1035" target="_blank" rel="noopener">RFC 1035</a></li>
</ol>

      
    </div>
    
  </div>