<div class="post">
<h1 class="postTitle">
<a class="postTitle2 vertical-middle" href="https://www.cnblogs.com/xuanyuan/p/13850548.html" id="cb_post_title_url">
<span>一口气看完45个寄存器，CPU核心技术大揭秘</span>
</a>
</h1>
<div class="clear"></div>
<div class="postBody">
<div class="blogpost-body" id="cnblogs_post_body">
<h2 data-tool="mdnice编辑器">序言</h2>
<p data-tool="mdnice编辑器">前段时间，我连续写了十来篇CPU底层系列技术故事文章，有不少读者私信我让我写一下CPU的寄存器。</p>
<p data-tool="mdnice编辑器">寄存器这个太多太复杂，不适合写故事，拖了很久，总算是写完了，这篇文章就来详细聊聊<strong>x86/x64架构</strong>的CPU中那些纷繁复杂的寄存器们。</p>
<p data-tool="mdnice编辑器">长文预警，时速较快，请系好安全带～起飞~</p>
<p><img alt="" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092047817-1852679462.png"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">自1946年冯·诺伊曼领导下诞生的世界上第一台通用电子计算机<strong>ENIAC</strong>至今，计算机技术已经发展了七十多载。</p>
<p data-tool="mdnice编辑器">从当初专用于数学计算的庞然大物，到后来大型机服务器时代，从个人微机技术蓬勃发展，到互联网浪潮席卷全球，再到移动互联网、云计算日新月异的当下，计算机变的形态各异，无处不在。</p>
<p data-tool="mdnice编辑器">这七十多年中，出现了数不清的编程语言，通过这些编程语言，又开发了无数的应用程序。</p>
<p><img alt="" height="425" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092059092-1887654328.png" width="601"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">可无论什么样的应用程序，什么样的编程语言，最终的程序逻辑都是要交付给CPU去执行实现的（当然这里有些不严谨，除了CPU，还有协处理器、GPU等等）。所以了解和学习CPU的原理都是对计算机基础知识的夯实大有裨益。</p>
<p data-tool="mdnice编辑器">在七十多年的漫长历程中，也涌现了不少架构的CPU。</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li>MIPS</li>
<li>PowerPC</li>
<li>x86/x64</li>
<li>IA64</li>
<li>ARM</li>
<li>······</li>
</ul>
</blockquote>
<p data-tool="mdnice编辑器">这篇文章就以市场应用最为广泛的x86-x64架构为目标，通过学习了解它内部的100个寄存器功能作用，来串联阐述CPU底层工作原理。</p>
<p data-tool="mdnice编辑器"><strong>通过这篇文章，你将了解到：</strong></p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li>CPU指令执行原理</li>
<li>内存寻址技术</li>
<li>软件调试技术原理</li>
<li>中断与异常处理</li>
<li>系统调用</li>
<li>CPU多任务技术</li>
</ul>
</blockquote>
<h2 data-tool="mdnice编辑器">什么是寄存器？</h2>
<p data-tool="mdnice编辑器">寄存器是CPU内部用来存放数据的一些小型存储区域，用来暂时存放参与运算的数据和运算结果以及一些CPU运行需要的信息。</p>
<p data-tool="mdnice编辑器">x86架构CPU走的是<strong>复杂指令集（CISC）</strong> 路线，提供了丰富的指令来实现强大的功能，与此同时也提供了大量寄存器来辅助功能实现。这篇文章将覆盖下面这些寄存器：</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li>通用寄存器</li>
<li>标志寄存器</li>
<li>指令寄存器</li>
<li>段寄存器</li>
<li>控制寄存器</li>
<li>调试寄存器</li>
<li>描述符寄存器</li>
<li>任务寄存器</li>
<li>MSR寄存器</li>
</ul>
</blockquote>
<h2 data-tool="mdnice编辑器">通用寄存器</h2>
<p data-tool="mdnice编辑器">首当其冲的是通用寄存器，这些的寄存器是程序执行代码最最常用，也最最基础的寄存器，程序执行过程中，绝大部分时间都是在操作这些寄存器来实现指令功能。</p>
<p data-tool="mdnice编辑器">所谓通用，即这些寄存器CPU没有特殊的用途，交给应用程序“随意”使用。注意，这个随意，我打了引号，对于有些寄存器，CPU有一些潜规则，用的时候要注意。</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li><strong>eax</strong>: 通常用来执行加法，函数调用的返回值一般也放在这里面</li>
<li><strong>ebx</strong>: 数据存取</li>
<li><strong>ecx</strong>: 通常用来作为计数器，比如for循环</li>
<li><strong>edx</strong>: 读写I/O端口时，edx用来存放端口号</li>
<li><strong>esp</strong>: 栈顶指针，指向栈的顶部</li>
<li><strong>ebp</strong>: 栈底指针，指向栈的底部，通常用<code>ebp+偏移量</code>的形式来定位函数存放在栈中的局部变量</li>
<li><strong>esi</strong>: 字符串操作时，用于存放数据源的地址</li>
<li><strong>edi</strong>: 字符串操作时，用于存放目的地址的，和esi两个经常搭配一起使用，执行字符串的复制等操作</li>
</ul>
</blockquote>
<p data-tool="mdnice编辑器">在x64架构中，上面的通用寄存器都扩展成为64位版本，名字也进行了升级。当然，为了兼容32位模式程序，使用上面的名字仍然是可以访问的，相当于访问64位寄存器的低32位。</p>
<blockquote data-tool="mdnice编辑器">
<p>rax rbx rcx rdx rsp rbp rsi rdi</p>
</blockquote>
<p data-tool="mdnice编辑器">除了扩展原来存在的通用寄存器，x64架构还引入了8个新的通用寄存器：</p>
<blockquote data-tool="mdnice编辑器">
<p><strong>r8-r15</strong></p>
</blockquote>
<p data-tool="mdnice编辑器">在原来32位时代，函数调用时，那个时候通用寄存器少，参数绝大多数时候是通过线程的栈来进行传递（当然也有使用寄存器传递的，比如著名的C++ <strong>this指针</strong>使用ecx寄存器传递，不过能用的寄存器毕竟不多）。</p>
<p data-tool="mdnice编辑器">进入x64时代，寄存器资源富裕了，参数传递绝大多数都是用寄存器来传了。<strong>寄存器传参的好处是速度快，减少了对内存的读写次数。</strong></p>
<p data-tool="mdnice编辑器">当然，具体使用栈还是用寄存器传参数，这个不是编程语言决定的，而是编译器在编译生成CPU指令时决定的，如果编译器非要在x64架构CPU上使用线程栈来传参那也不是不行，这个对高级语言是无感知的。</p>
<h2 data-tool="mdnice编辑器">标志寄存器</h2>
<p data-tool="mdnice编辑器">标志寄存器，里面有众多标记位，记录了CPU执行指令过程中的一系列状态，这些标志大都由CPU自动设置和修改：</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li>CF 进位标志</li>
<li>PF 奇偶标志</li>
<li>ZF 零标志</li>
<li>SF 符号标志</li>
<li>OF 补码溢出标志</li>
<li>TF 跟踪标志</li>
<li>IF 中断标志</li>
<li>······</li>
</ul>
</blockquote>
<p><img alt="" height="551" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092122855-1111960429.png" width="705"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">在x64架构下，原来的eflags寄存器升级为64位的rflags，不过其高32位并没有新增什么功能，保留为将来使用。</p>
<h2 data-tool="mdnice编辑器">指令寄存器</h2>
<blockquote data-tool="mdnice编辑器">
<p><strong>eip</strong>: 指令寄存器可以说是CPU中最最重要的寄存器了，它指向了下一条要执行的指令所存放的地址，CPU的工作其实就是不断取出它指向的指令，然后执行这条指令，同时指令寄存器继续指向下面一条指令，如此不断重复，这就是CPU工作的基本日常。</p>
</blockquote>
<p data-tool="mdnice编辑器">而在漏洞攻击中，黑客想尽办法费尽心机都想要修改指令寄存器的地址，从而能够执行恶意代码。</p>
<p data-tool="mdnice编辑器">同样的，在x64架构下，32位的eip升级为64位的<strong>rip</strong>寄存器。</p>
<h2 data-tool="mdnice编辑器">段寄存器</h2>
<p data-tool="mdnice编辑器">段寄存器与CPU的内存寻址技术紧密相关。</p>
<p data-tool="mdnice编辑器">早在16位的8086CPU时代，内存资源宝贵，CPU使用分段式内存寻址技术：</p>
<p><img alt="" height="372" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092134901-2106302430.png" width="675"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">16位的寄存器能寻址的范围是64KB，通过引入段的概念，将内存空间划分为不同的区域：分段，通过段基址+段内偏移段方式来寻址。</p>
<p data-tool="mdnice编辑器">这样一来，段的基地址保存在哪里呢？8086CPU专门设置了几个段寄存器用来保存段的基地址，这就是段寄存器段的由来。</p>
<p data-tool="mdnice编辑器">段寄存器也是16位的。</p>
<p data-tool="mdnice编辑器">段寄存器有下面6个，前面4个是早期16位模式就引入了，到了32位时代，又新增了fs和gs两个段寄存器。</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li><strong>cs</strong>: 代码段</li>
<li><strong>ds</strong>: 数据段</li>
<li><strong>ss</strong>: 栈段</li>
<li><strong>es</strong>: 扩展段</li>
<li><strong>fs</strong>: 数据段</li>
<li><strong>gs</strong>: 数据段</li>
</ul>
</blockquote>
<p data-tool="mdnice编辑器">段寄存器里面存储的内容与CPU当前工作的内存寻址模式紧密相关。</p>
<p data-tool="mdnice编辑器">当CPU处于16位实地址模式下时，段寄存器存储段的基地址，寻址时，将段寄存器内容左移4位（乘以16）得到段基地址+段内偏移得到最终的地址。</p>
<p data-tool="mdnice编辑器">当CPU工作于保护模式下，段寄存器存储的内容不再是段基址了，此时的段寄存器中存放的是<strong>段选择子</strong>，用来指示当前这个段寄存器“指向”的是哪个分段。</p>
<p data-tool="mdnice编辑器">注意我这里的指向打了引号，段寄存器中存储的并不是内存段的直接地址，而是段选择子，它的结构如下：</p>
<p><img alt="" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092148178-1077865177.png"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">16个bit长度的段寄存器内容划分了三个字段：</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li><strong>PRL</strong>: 特权请求级，就是我们常说的ring0-ring3四个特权级。</li>
<li><strong>TI</strong>: 0表示用的是全局描述符表GDT，1表示使用的是局部描述符表LDT。</li>
<li><strong>Index</strong>: 这是一个表格中表项的索引值，这个表格叫<strong>内存描述符表</strong>，它的每一个表项都描述了一个内存分段。</li>
</ul>
</blockquote>
<p data-tool="mdnice编辑器">这里提到了两个表，全局描述符表GDT和局部描述符表LDT，关于这两个表的介绍，下面介绍描述符寄存器时再详述，这里只需要知道，这是CPU支持分段式内存管理需要的表格，放在内存中，表格中的每一项都是一个描述符，记录了一个内存分段的信息。</p>
<p data-tool="mdnice编辑器">保护模式下的段寄存器和段描述符到最后的内存分段，通过下图的方式联系在一起：</p>
<p><img alt="" height="484" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092156224-482218534.png" width="606"/></p>
<p> </p>
<p> </p>
<hr data-tool="mdnice编辑器"/>
<p data-tool="mdnice编辑器">通用寄存器、段寄存器、标志寄存器、指令寄存器，这四组寄存器共同构成了一个基本的指令执行环境，一个线程的上下文也基本上就是这些寄存器，在执行线程切换的时候，就是修改它们的内容。</p>
<p><img alt="" height="616" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092206010-778996206.png" width="469"/></p>
<p> </p>
<p> </p>
<h2 data-tool="mdnice编辑器">控制寄存器</h2>
<p data-tool="mdnice编辑器">控制寄存器是CPU中一组相当重要的寄存器，我们知道eflags寄存器记录了当前运行线程的一系列关键信息。</p>
<p data-tool="mdnice编辑器">那CPU运行过程中自身的一些关键信息保存在哪里呢？答案是控制寄存器！</p>
<p><img alt="" height="493" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092216832-1468763401.png" width="663"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">32位CPU总共有cr0-cr4共5个控制寄存器，64位增加了cr8。他们各自有不同的功能，但都存储了CPU工作时的重要信息：</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li><strong>cr0</strong>: 存储了CPU控制标记和工作状态</li>
<li><strong>cr1</strong>: 保留未使用</li>
<li><strong>cr2</strong>: 页错误出现时保存导致出错的地址</li>
<li><strong>cr3</strong>: 存储了当前进程的虚拟地址空间的重要信息——<strong>页目录</strong>地址</li>
<li><strong>cr4</strong>: 也存储了CPU工作相关以及当前人任务的一些信息</li>
<li><strong>cr8</strong>: 64位新增扩展使用</li>
</ul>
</blockquote>
<p data-tool="mdnice编辑器">其中，CR0尤其重要，它包含了太多重要的CPU信息，值得单独关注一下：</p>
<p><img alt="" height="114" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092226908-137103459.png" width="545"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">一些重要的标记位含义如下：</p>
<p data-tool="mdnice编辑器"><code>PG</code>: 是否启用内存分页</p>
<p data-tool="mdnice编辑器"><code>AM</code>: 是否启用内存对齐自动检查</p>
<p data-tool="mdnice编辑器"><code>WP</code>: 是否开启内存写保护，若开启，对只读页面尝试写入时将触发异常，这一机制常常被用来实现<strong>写时复制</strong>功能</p>
<p data-tool="mdnice编辑器"><code>PE</code>: 是否开启保护模式</p>
<p data-tool="mdnice编辑器">除了CR0，另一个值得关注的寄存器是CR3，它保存了当前进程所使用的虚拟地址空间的页目录地址，可以说是整个虚拟地址翻译中的顶级指挥棒，在进程空间切换的时候，CR3也将同步切换。</p>
<h2 data-tool="mdnice编辑器">调试寄存器</h2>
<p data-tool="mdnice编辑器">在x86/x64CPU内部，还有一组用于支持软件调试的寄存器。</p>
<p data-tool="mdnice编辑器">调试，对于我们程序员是家常便饭，必备技能。但你想过你的程序能够被调试背后的原理吗？</p>
<p data-tool="mdnice编辑器">程序能够被调试，关键在于能够被中断执行和恢复执行，被中断的地方就是我们设置的断点。那程序是如何能在遇到断点的时候停下来呢？</p>
<p><img alt="" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092237679-1508211828.png"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">对于一些解释执行（PHP、Python、JavaScript）或虚拟机执行（Java）的高级语言，这很容易办到，因为它们的执行都在解释器/虚拟机的掌控之中。</p>
<p data-tool="mdnice编辑器">而对于像C、C++这样的“底层”编程语言，程序代码是直接编译成CPU的机器指令来执行的，这就需要CPU来提供对于调试的支持了。</p>
<p data-tool="mdnice编辑器">对于通常的断点，也就是程序执行到某个位置下就停下来，这种断点实现的方式，在x86/x64上，是利用了一条<strong>软中断</strong>指令：<strong>int 3</strong>来进行实现的。</p>
<p data-tool="mdnice编辑器">注意，这里的<strong>int</strong>不是指高级语言里面的整数，而是表示interrupt中断的意思，是一条汇编指令，int 3则表示中断向量号为3的中断。</p>
<p data-tool="mdnice编辑器">在我们使用调试器下断点时，调试器将会把对应位置的原来的指令替换为一个int 3指令，机器码为0xCC。这个动作对我们是透明的，我们在调试器中看到的依然是原来的指令，但实际上内存中已经不是原来的指令了。</p>
<p data-tool="mdnice编辑器">顺便提一句，两个0xCC是汉字【烫】的编码，在一些编译器里，会给线程的栈中填充大量的0xCC，如果程序出错的时候，我们经常会看到很多<strong>烫烫烫</strong>出现，就是这个原因。</p>
<p><img alt="" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092244319-189929590.png"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">言归正传，CPU在执行这条int 3指令时，将自动触发中断处理流程（虽然这实际上不是一个真正的中断），CPU将取出IDTR寄存器指向的中断描述符表IDT的第3项，执行里面的中断处理函数。</p>
<p data-tool="mdnice编辑器">而这个中断描述符表，早在操作系统启动之初，就已经提前安排好了，所以执行这条指令后，操作系统的中断处理函数将介入，来处理这一事件。</p>
<p data-tool="mdnice编辑器">后面的过程就多了，简单来说，操作系统会把触发这一事件的进程冻结起来，随后将这一事件发送到调试器，调试器拿到之后就知道目标进程触发断点了。这个时候，咱们程序员就能通过调试器的UI交互界面或者命令行调试接口来调试目标进程，查看堆栈、查看内存、变量都随你。</p>
<p data-tool="mdnice编辑器">如果我们要继续运行，调试器将会把之前修改的int 3指令给恢复回去，然后告知操作系统：我处理完了，把目标进程解冻吧！</p>
<p data-tool="mdnice编辑器">上面简单描述了一下普通断点的实现原理。现在思考一个场景：我们发现一个bug，某个全局整数型变量的值老是莫名其妙被修改，但你发现有很多线程，很多函数都有可能会去修改这个变量，你想找出到底谁干的，怎么办？</p>
<p data-tool="mdnice编辑器">这个时候上面的普通断点就没办法了，你需要一种新的断点：<strong>硬件断点</strong>。</p>
<p data-tool="mdnice编辑器">这时候就该本小节的主人公调试寄存器登场表演了。</p>
<p><img alt="" height="586" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092251352-112762943.png" width="555"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">在x86架构CPU内部，提供了8个调试寄存器DR0~DR7。</p>
<p data-tool="mdnice编辑器"><strong>DR0~DR3</strong>：这是四个用于存储地址的寄存器</p>
<p data-tool="mdnice编辑器"><strong>DR4~DR5</strong>：这两个有点特殊，受前面提到的CR4寄存器中的标志位DE位控制，如果CR4的DE位是1，则DR4、DR5是不可访问的，访问将触发异常。如果CR4的DE位是0，则DR4和DR5将会变成DR6和DR7的别名，相当于做了一个软链接。这样做是为了将DR4、DR5保留，以便将来扩展调试功能时使用。</p>
<p data-tool="mdnice编辑器"><strong>DR6</strong>：这个寄存器中存储了硬件断点触发后的一些状态信息</p>
<p data-tool="mdnice编辑器"><strong>DR7</strong>：调试控制寄存器，这里面记录了对DR0-DR3这四个寄存器中存储地址的中断方式（是对地址的读，还是写，还是执行）、数据长度（1/2/4个字节）以及作用范围等信息</p>
<p data-tool="mdnice编辑器">通过调试器的接口设置硬件断点后，CPU在执行代码的过程中，如果满足条件，将自动中断下来。</p>
<p data-tool="mdnice编辑器">回答前面提出的问题，想要找出是谁偷偷修改了全局整形变量，只需要通过调试器设置一个硬件写入断点即可。</p>
<h2 data-tool="mdnice编辑器">描述符寄存器</h2>
<p data-tool="mdnice编辑器">所谓<strong>描述符</strong>，其实就是一个数据结构，用来记录一些信息，‘描述’一个东西。把很多个描述符排列在一起，组成一个表，就成了描述符表。再使用一个寄存器来指向这个表，这个寄存器就是<strong>描述符寄存器</strong>。</p>
<p data-tool="mdnice编辑器">在x86/x64系列CPU中，有三个非常重要的描述符寄存器，它们分别存储了三个地址，指向了三个非常重要的描述符表。</p>
<p data-tool="mdnice编辑器"><code>gdtr</code>: 全局描述符表寄存器，前面提到，CPU现在使用的是段+分页结合的内存管理方式，那系统总共有那些分段呢？这就存储在一个叫全局描述符表（<strong>GDT</strong>）的表格中，并用gdtr寄存器指向这个表。这个表中的每一项都描述了一个内存段的信息。</p>
<p data-tool="mdnice编辑器"><code>ldtr</code>: 局部描述符表寄存器，这个寄存器和上面的gdtr一样，同样指向的是一个段描述符表（<strong>LDT</strong>）。不同的是，GDT是全局唯一，LDT是局部使用的，可以创建多个，随着任务段切换而切换（下文介绍任务寄存器会提到）。</p>
<p><img alt="" height="537" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092302309-1881350470.png" width="641"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">GDT和LDT中的表项，就是段描述符，描述了一个内存分段的信息，其结构如下：</p>
<p><img alt="" height="345" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092310503-1242339151.png" width="599"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">一个表项占据8个字节（32位CPU），里面存储了一个内存分段的诸多信息：基地址、大小、权限、类型等信息。</p>
<p data-tool="mdnice编辑器">除了这两个段描述符寄存器，还有一个非常重要的描述符寄存器：</p>
<p data-tool="mdnice编辑器"><code>idtr</code>: 中断描述符表寄存器，指向了<strong>中断描述符表IDT</strong>，这个表的每一项都是一个中断处理描述符，当CPU执行过程中发生了硬中断、异常、软中断时，将自动从这个表中定位对应的表项，里面记录了发生中断、异常时该去哪里执行处理函数。</p>
<p><img alt="" height="369" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092319154-767700040.png" width="649"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">IDT中的表项称为<strong>Gate</strong>，中文意思为<strong>门</strong>，因为这是应用程序进入内核的主要入口。虽然表的名字叫中断描述符表，但表中存储的不全是中断描述符，IDT中的表项存在三种类型，对应三种类型的门：</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li><strong>任务门</strong></li>
<li><strong>陷阱门</strong></li>
<li><strong>中断门</strong></li>
</ul>
</blockquote>
<p><img alt="" height="546" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092328623-224955199.png" width="541"/></p>
<p> </p>
<p> </p>
<p data-tool="mdnice编辑器">三种描述符中都存储了处理这个中断/异常/任务时该去哪里处理的地址。三种门用途不一，其中中断门是真正意义上的中断，而像前面提到的调试指令int 3以及老式的系统调用指令int 2e/int 80都属于陷阱门。任务门则用的较少，要了解任务门，先了解下任务寄存器。</p>
<h2 data-tool="mdnice编辑器">任务寄存器</h2>
<p data-tool="mdnice编辑器">现代操作系统，都是支持多任务并发运行的，x86架构CPU为了顺应时代潮流，在硬件层面上提供了专门的机制用来支持多任务的切换，这体现在两个方面：</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li>CPU内部设置了一个专用的寄存器——<strong>任务寄存器TR</strong>，它指向当前运行的任务。</li>
</ul>
<img alt="" height="440" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092339264-1094477358.png" width="547"/>
<p> </p>
<p> </p>
<br/>
<ul class="list-paddingleft-2">
<li>定义了描述任务的数据结构<strong>TSS</strong>，里面存储了一个任务的上下文（一系列寄存器的值），下图是一个32位CPU的TSS结构图：</li>
<li><img alt="" height="486" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092357155-94193989.png" width="389"/>
<p> </p>
<p> </p>
</li>
</ul>
</blockquote>
<p data-tool="mdnice编辑器">x86CPU的构想是每一个任务对应一个TSS，然后由TR寄存器指向当前的任务，执行任务切换时，修改TR寄存器的指向即可，这是硬件层面的多任务切换机制。</p>
<p data-tool="mdnice编辑器">这个构想其实还是很不错的，然而现实却打了脸，包括Linux和Windows在内的主流操作系统都没有使用这个机制来进行线程切换，而是自己使用软件来实现多线程切换。</p>
<p data-tool="mdnice编辑器">所以，绝大多数情况下，TR寄存器都是指向固定的，即便线程切换了，TR寄存器仍然不会变化。</p>
<p data-tool="mdnice编辑器">注意，我这里说的的是绝大多数情况，而没有说死。虽然操作系统不依靠TSS来实现多任务切换，但这并不意味着CPU提供的TSS操作系统一点也没有使用。还是存在一些特殊情况，如一些异常处理会使用到TSS来执行处理。</p>
<p data-tool="mdnice编辑器">下面这张图，展示了控制寄存器、描述符寄存器、任务寄存器构成的全貌：</p>
<p><img alt="" height="667" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092416869-1485459193.png" width="542"/></p>
<p> </p>
<p> </p>
<h2 data-tool="mdnice编辑器">模型特定寄存器</h2>
<p data-tool="mdnice编辑器">从80486之后的x86架构CPU，内部增加了一组新的寄存器，统称为<strong>MSR寄存器</strong>，中文直译是模型特定寄存器，意思是这些寄存器不像上面列出的寄存器是固定的，这些寄存器可能随着不同的版本有所变化。这些寄存器主要用来支持一些新的功能。</p>
<p data-tool="mdnice编辑器">随着x86CPU不断更新换代，MSR寄存器变的越来越多，但与此同时，有一部分MSR寄存器随着版本迭代，慢慢固化下来，成为了变化中那部分不变的，这部分MSR寄存器，Intel将其称为Architected MSR，这部分MSR寄存器，在命名上，统一加上了<strong>IA32</strong>的前缀。</p>
<p data-tool="mdnice编辑器">这里选取三个代表性的MSR简单介绍一下：</p>
<blockquote data-tool="mdnice编辑器">
<ul class="list-paddingleft-2">
<li>IA32_SYSENTER_CS</li>
<li>IA32_SYSENTER_ESP</li>
<li>IA32_SYSENTER_EIP</li>
</ul>
</blockquote>
<p data-tool="mdnice编辑器">这三个MSR寄存器是用来实现<strong>快速系统调用</strong>。</p>
<p data-tool="mdnice编辑器">在早期的x86架构CPU上，系统调用依赖于软中断实现，类似于前面调试用到的int 3指令，在Windows上，系统调用用到的是<strong>int 2e</strong>，在Linux上，用的是<strong>int 80</strong>。</p>
<p data-tool="mdnice编辑器">软中断毕竟还是比较慢的，因为执行软中断就需要内存查表，通过IDTR定位到IDT，再取出函数进行执行。</p>
<p data-tool="mdnice编辑器">系统调用是一个频繁触发的动作，如此这般势必对性能有所影响。在进入奔腾时代后，就加上了上面的三个MSR寄存器，分别存储了执行系统调用后，内核系统调用入口函数所需要的段寄存器、堆栈栈顶、函数地址，不再需要内存查表。快速系统调用还提供了专门的CPU指令<strong>sysenter/sysexit</strong>用来发起系统调用和退出系统调用。</p>
<p data-tool="mdnice编辑器">在64位上，这一对指令升级为<strong>syscall/sysret</strong>。</p>
<h2 data-tool="mdnice编辑器">总结</h2>
<p data-tool="mdnice编辑器">以上就是全部要介绍的寄存器了，需要说明一下的是，这并不是x86CPU全部所有的寄存器，除了这些，还存在XMM、MMX、FPU浮点数运算等其他寄存器。</p>
<p data-tool="mdnice编辑器">这篇文章以x86/x64架构CPU为目标，通过对CPU内部寄存器的阐述，串讲了CPU执行代码机制、内存寻址技术、中断与异常处理、多任务管理、系统调用、调试原理等多种计算机底层知识。</p>
<p data-tool="mdnice编辑器"><strong>文章写作不容易，欢迎大家转发支持~</strong></p>
<p><img alt="" height="208" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092435480-214433787.png" width="249"/></p>
<p> </p>
<p> </p>
<h2 data-tool="mdnice编辑器">往期TOP5文章</h2>
<p data-tool="mdnice编辑器"><a data-linktype="2" href="https://mp.weixin.qq.com/s?__biz=MzIyNjMxOTY0NA==&amp;mid=2247486528&amp;idx=1&amp;sn=3f7b09eb21969fdb16f5b0805ff69fed&amp;scene=21#wechat_redirect">我是Redis，MySQL大哥被我害惨了！</a></p>
<p data-tool="mdnice编辑器"><a data-linktype="2" href="https://mp.weixin.qq.com/s?__biz=MzIyNjMxOTY0NA==&amp;mid=2247484717&amp;idx=1&amp;sn=2c1dd6c389c8476eb4fd178c714eaafc&amp;scene=21#wechat_redirect">CPU明明8个核，网卡为啥拼命折腾一号核？</a></p>
<p data-tool="mdnice编辑器"><a data-linktype="2" href="https://mp.weixin.qq.com/s?__biz=MzIyNjMxOTY0NA==&amp;mid=2247484178&amp;idx=1&amp;sn=7d8e5efe7cba41122a6d978a08058627&amp;scene=21#wechat_redirect">因为一个跨域请求，我差点丢了饭碗</a></p>
<p data-tool="mdnice编辑器"><a data-linktype="2" href="https://mp.weixin.qq.com/s?__biz=MzIyNjMxOTY0NA==&amp;mid=2247484072&amp;idx=1&amp;sn=ad1de598214dbb4eec652789d500d3a6&amp;scene=21#wechat_redirect">完了！CPU一味求快出事儿了！</a></p>
<p data-tool="mdnice编辑器"><a data-linktype="2" href="https://mp.weixin.qq.com/s?__biz=MzIyNjMxOTY0NA==&amp;mid=2247484076&amp;idx=1&amp;sn=890977e58f86a4fb3b6a26b487697bf8&amp;scene=21#wechat_redirect">哈希表哪家强？几大编程语言吵起来了！</a></p>
<p><img alt="" height="170" loading="lazy" src="https://img2020.cnblogs.com/blog/659280/202010/659280-20201021092449945-1805412152.png" width="425"/></p>
<p> </p>
</div>
<div id="MySignature"></div>
<div class="clear"></div>
<div id="blog_post_info_block">
<div id="blog_post_info"></div>
<div class="clear"></div>
<div id="post_next_prev"></div>
</div>
</div>
<div class="postDesc">posted @ 
<span id="post-date">2020-10-21 09:25</span> 
<a href="https://www.cnblogs.com/xuanyuan/">轩辕之风</a> 
阅读(<span id="post_view_count">264</span>) 
评论(<span id="post_comment_count">3</span>) 
<a href="https://i.cnblogs.com/EditPosts.aspx?postid=13850548" rel="nofollow">编辑</a> 
<a href="javascript:void(0)" onclick="AddToWz(13850548);return false;">收藏</a></div>
</div>
