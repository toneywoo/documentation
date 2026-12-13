---
seo_title: "Armbian 代码评审流程与指南"
description: "Armbian 开发代码评审流程与指南：谁可以评审、批准与合并 PR，以及对贡献者的要求。"
---

> 译自 [docs/Development-Code_Review_Procedures_and_Guidelines.md](../docs/Development-Code_Review_Procedures_and_Guidelines.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](INDEX.md)

<div id="doc" class="markdown-body container-fluid"><h2 id="Development-Code-Review-Procedures-and-Guidelines">开发代码评审流程与指南</h2><p>
    这个主题应该能让作为开发者的你简要了解你<em>应该</em>做什么、<em>必须</em>做什么，以及<em>可以</em>和<em>不可以</em>做什么。你作为开发者能从 Armbian 期待什么，以及我们对你期待什么。
</p><p>
</p><h2 id="Requirements"><strong>要求：</strong></h2><p></p><p>
	即使你可能已经是一名开发者，为了确认起见，这里还是列出这个流程的期望概要：
</p><table>
<thead>
<tr>
<th></th>
<th style="text-align:center">评审</th>
<th style="text-align:center">批准</th>
<th style="text-align:center">合并</th>
</tr>
</thead>
<tbody>
<tr>
<td>Github ID</td>
<td style="text-align:center"><img class="emoji" alt=":white_check_mark:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/white_check_mark.png"></td>
<td style="text-align:center"><img class="emoji" alt=":x:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/x.png"></td>
<td style="text-align:center"><img class="emoji" alt=":x:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/x.png"></td>
</tr>
<tr>
<td>Armbian Github 组织协作者（Collaborator）</td>
<td style="text-align:center"><img class="emoji" alt=":white_check_mark:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/white_check_mark.png"></td>
<td style="text-align:center"><img class="emoji" alt=":white_check_mark:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/white_check_mark.png"></td>
<td style="text-align:center"><img class="emoji" alt=":x:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/x.png"></td>
</tr>
<tr>
<td>Armbian Github 组织成员（Member）</td>
<td style="text-align:center"><img class="emoji" alt=":white_check_mark:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/white_check_mark.png"></td>
<td style="text-align:center"><img class="emoji" alt=":white_check_mark:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/white_check_mark.png"></td>
<td style="text-align:center"><img class="emoji" alt=":white_check_mark:" src="https://docs.lane-fu.com/build/emojify.js/dist/images/basic/white_check_mark.png"></td>
</tr>
</tbody>
</table><p>Armbian 组织成员必须拥有：</p><ul>
<li>Armbian 社区论坛的账号</li>
<li>Armbian Jira 的账号</li>
        <ol>
        <li><a href=https://id.atlassian.com>注册 Atlassian 账号</a></li>
        <li><a href=https://armbian.atlassian.net/login.jsp>申请 Armbian Jira 的读写权限</a></li>
        </ol>
<li>GitHub 账号启用了 2FA（两步验证）</li>
</ul><p>你<strong>应该</strong>掌握开发基础，比如怎么让你的硬件跑起一个 Armbian 镜像、做基本调试、构建内核，以及怎么使用 Armbian 构建系统。</p><p>
</p><h2 id="Code-Review"><strong>代码评审：</strong></h2><p></p><p>
    <b>关于 PR 与代码评审的一些有益指南</b>
</p><p>
	人们常说编程是半门艺术、半门科学——那是因为很多情况下一个问题没有唯一的简单解法。或者就算有，我们可能也不知道。还有一个著名的玩笑：如果房间里有 n 个开发者，那么关于事情该怎么做就有 n+1 种意见。话虽如此，下面这些指南应该能在提交或评审代码时减少摩擦。
</p><h2 id="The-most-important-thing"><strong>最重要的一件事</strong></h2><b>代码得能用。</b><br><br><p>除非你开的 PR（"pull request"，合并请求）是作为进行中的工作，否则代码应该在设备或模拟器上构建并测试过。不要依赖 CI 测试自动化！</p><p>如果你动过构建文件、改过构建设置，那么从头测试整个构建（clean build）以及所有类型与变体是有用的。如果你更新了外部库，测试对应的功能。如果你改了构建版本号，做一次构建并测试版本号是否正确。</p><p>让人评审你的代码是一回事，但除非明确要求，你不应该指望他们也替你测试代码。</p><p></p><h2 id="Context">语境</h2><p>很多指南忘了提的一个重要事情是 PR 的语境：有时是一次大重构，有时是一个新功能，有时是一个 bugfix。其中一些可能比另一些更紧急，有时你顶着尽快发布的压力，所以代码可能不完美、或者没有测试、或者代码不可扩展。<b>这没关系。</b></p><h2 id="Everyone">每个人</h2><li>没有完美的代码：够好通常就够好了。话虽如此，尽量把每分钟 WTF 的数量降到最低。</li><li>接受很多编程决定是观点之争。讨论取舍、你偏好哪个，然后尽快达成一致。</li><li>请求澄清。（"我没看懂。能解释一下吗？"）</li><li>提供澄清，解释你为达成所讨论的解决方案做了哪些决定。
    避免使用可能被视为针对个人特质的词。（"笨"、"蠢"）。假定每个人都是聪明且善意的。</li><li>保持谦逊。（"我不确定——我们查一下。"）</li><li>不要使用夸张说法（"总是"、"从不"、"没完没了"、"什么都没有"）。避免讽刺。</li><li>记住你们都在同一边——目标是让代码更好。理解有时你的想法会被否决。即使最后证明你是对的，也不要报复或说"我早就说过"。</li><li>如果"我没看懂"或"另一种解法："的评论太多，就用同步方式谈（比如聊天、屏幕共享、当面）。PR 不应该成为长时间讨论（架构或其他）的场所。 </li><li>把缺了什么或可以改进之处的备注写进 PR 描述或评论里。你也可以开一个 Jira ticket，写上讨论点、可能的问题或待办事项，离线讨论。</li><h2 id="As-a-Code-Submitter">作为代码提交者</h2><li>一个 PR 应该只讲一件事。如果你在一个 PR 里做多件事，就很难评审。如果你是边改边修，可以做成原子提交，然后把这些提交 cherry-pick 到单独的分支，让 PR 保持干净。</li><li>尽量把 PR 保持小。</li><li>有 PR 描述是有用的。此外，你还可以链接到 Jira ticket。 </li><li>理想情况下，PR 提交时就应该是完成品。如果 PR 还在进行中，在标题里加 (WIP) 或 [WIP]。</li><li>你应该有至少覆盖逻辑的测试，理想情况下还覆盖输入/输出参数与方法。（取决于语境）</li><li>需要时记得加一个文档 PR：https://github.com/armbian/documentation</li><h2 id="As-a-Reviewer">作为评审者</h2><li>评审代码是正常工作日的一部分。你应该尽可能经常地查看开放/更新的 PR / Jira ticket。</li><li>用询问，不要用命令。（"你觉得试试……怎么样？"而不是"别做……"）</li><li>提供简化或改进代码的办法。</li><li>代码美化与重构应当是下个 sprint 的任务，除了明显且容易修的东西。</li><li>沟通清楚哪些想法你态度强烈、哪些不强烈。解释你认为代码应该改的理由。（不符合风格指南？还是个人偏好？）</li><li>如果你强烈不同意，考虑隔几分钟再回复；三思而后行。</li><li>提供替代实现，但假定作者已经考虑过它们。（"你觉得在这里用一个自定义 validator 怎么样？"）</li><li>如果讨论变得太理论化或触及大的架构问题，把讨论移到线下。同时，让作者对替代实现做最终决定。</li><li>不要把代码当人质。记住语境和最重要的一件事——它能用吗？</li><h2 id="Merging-a-merge-request"><strong>合并合并请求</strong></h2><h4 id="Before-making-the-decision-to-merge">做合并决定之前：</h4><li>设一个里程碑。</li><li>考虑 Github CI 机器人、代码质量机器人及其他报告的警告与错误。除非能为该违规给出强有力的理由，否则应在合并前解决。如果 PR 带着任何失败的 job 被合并，必须发一条评论说明。</li><li>如果 PR 同时包含质量相关与非质量相关的改动，应在质量相关改动被不止一位软件工程师批准后，由相关维护者或资深软件工程师合并。</li><br><p>如果一个 PR 根本上已经就绪、只差琐碎修正（比如错别字），考虑用行动倾向直接做这些改动，而不必回到作者。你可以用 suggest changes（建议修改）功能把你的建议应用到 PR 上。</p><p><b>注意：</b></p><li>合并仅限于 Armbian Github 组织成员，如果你还没被邀请，可以<a href="https://www.armbian.com/contact/" target="_blank" rel="noopener">在这里申请</a>成为成员。</li><li>如果改动不是直截了当的，请优先让作者自己改。</li><li>应用建议之前，编辑 PR 确认 squash and merge（压缩合并）已启用</li><br><p><em><strong>作者无权合并自己的 PR，需要寻求另一位维护者/开发者的批准才能合并。</strong></em></p><h2 id="Armbians-Assistance"><strong>Armbian 的协助</strong></h2><p></p><p>如果你关于成为开发者有问题，想更深入地了解构建框架，Armbian 会以<em>尽力而为</em>的方式指引你到合适的文档或信息。如果时间允许、由我们酌情决定，我们会尽力亲自为你讲解和教授我们流程的各个方面。如果尽力而为的指引不够，联系我们获取<a href="https://www.armbian.com/contact/" target="_blank" rel="noopener">专业协助</a>。</p><p>如果你有任何顾虑，请毫不犹豫地通过论坛、IRC 或 Discord 联系我们。<em><strong>Armbian 在乎在乎 Armbian 的人</strong></em>&nbsp; <span><img alt=":)" data-emoticon="true" height="20" src="https://forum.armbian.com/uploads/emoticons/default_smile.png" title=":)" width="20"></span></p><h3 id="References--Sources"><i>参考 / 来源：</i></h3><ul>
<li><a href="https://github.com/thoughtbot/guides/tree/master/code-review" target="_blank" rel="noopener">https://github.com/thoughtbot/guides/tree/master/code-review</a></li>
<li><a href="https://github.com/blog/1943-how-to-write-the-perfect-pull-request/" target="_blank" rel="noopener">https://github.com/blog/1943-how-to-write-the-perfect-pull-request</a></li>
<li><a href="https://blog.codinghorror.com/the-ten-commandments-of-egoless-programming/" target="_blank" rel="noopener">https://blog.codinghorror.com/the-ten-commandments-of-egoless-programming/</a></li>
<li><a href="https://hackernoon.com/tagged/code-review" target="_blank" rel="noopener">https://hackernoon.com/tagged/code-review</a></li>
<li><a href="https://hackernoon.com/the-art-of-pull-requests-6f0f099850f9" target="_blank" rel="noopener">https://hackernoon.com/the-art-of-pull-requests-6f0f099850f9</a></li>
<li><a href="https://gist.github.com/mrsasha/8d511770ad9b282f3a5d0f5c8acdd10e" target="_blank" rel="noopener">https://gist.github.com/mrsasha/8d511770ad9b282f3a5d0f5c8acdd10e</a></li>
<li><a href="https://docs.gitlab.com/ee/development/code_review.html#everyone" target="_blank" rel="noopener">https://docs.gitlab.com/ee/development/code_review.html#everyone</a></li>
</ul></div>