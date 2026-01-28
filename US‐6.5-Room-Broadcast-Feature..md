<html>
<body>
<!--StartFragment--><h2 data-start="204" data-end="217">🧩 Summary</h2>
<p data-start="218" data-end="285"><strong data-start="218" data-end="285">Enhance <code data-start="228" data-end="246">BroadcastService</code> to support targeted message delivery</strong></p>
<p data-start="287" data-end="484">This update introduces a new method <code data-start="323" data-end="345">broadcastToTargets()</code> within the <code data-start="357" data-end="375">BroadcastService</code> class, enabling message broadcasting to specific WebSocket sessions instead of global or room-wide delivery.</p>
<hr data-start="486" data-end="489">
<h2 data-start="491" data-end="514">⚙️ Technical Details</h2>
<h3 data-start="516" data-end="547"><strong data-start="520" data-end="547">Implementation Overview</strong></h3>
<ul data-start="548" data-end="1493">
<li data-start="548" data-end="909">
<p data-start="550" data-end="630"><strong data-start="550" data-end="560">Added:</strong> <code data-start="561" data-end="628">broadcastToTargets(MessageDTO dto, Collection&lt;String&gt; sessionIds)</code></p>
<ul data-start="633" data-end="909">
<li data-start="633" data-end="701">
<p data-start="635" data-end="701">Resolves each session using <code data-start="663" data-end="698">SessionRegistry.findSessionById()</code>.</p>
</li>
<li data-start="704" data-end="781">
<p data-start="706" data-end="781">Sends serialized JSON messages only to valid and open WebSocket sessions.</p>
</li>
<li data-start="784" data-end="829">
<p data-start="786" data-end="829">Skips null or closed sessions gracefully.</p>
</li>
<li data-start="832" data-end="909">
<p data-start="834" data-end="909">Continues broadcasting even if one session fails (robust error handling).</p>
</li>
</ul>
</li>
<li data-start="911" data-end="1170">
<p data-start="913" data-end="935"><strong data-start="913" data-end="935">Message Formatting</strong></p>
<ul data-start="938" data-end="1170">
<li data-start="938" data-end="1091">
<p data-start="940" data-end="1045">Messages belonging to a room (identified by <code data-start="984" data-end="992">roomId</code> starting with <code data-start="1007" data-end="1010">#</code>) are automatically formatted as:</p>
<pre class="overflow-visible! px-0!" data-start="1050" data-end="1091"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>[</span><span><span class="hljs-meta">#roomId] sender: message</span></span><span>
</span></span></code></div></div></pre>
</li>
<li data-start="1094" data-end="1170">
<p data-start="1096" data-end="1170">Non-room or private messages are sent <strong data-start="1134" data-end="1143">as-is</strong> without prefix formatting.</p>
</li>
</ul>
</li>
<li data-start="1172" data-end="1493">
<p data-start="1174" data-end="1201"><strong data-start="1174" data-end="1201">Validation Improvements</strong></p>
<ul data-start="1204" data-end="1493">
<li data-start="1204" data-end="1290">
<p data-start="1206" data-end="1290">Added null-check for <code data-start="1227" data-end="1235">sender</code> and <code data-start="1240" data-end="1249">content</code> to prevent invalid broadcast attempts.</p>
</li>
<li data-start="1293" data-end="1405">
<p data-start="1295" data-end="1405">Added detailed logging (<code data-start="1319" data-end="1350">[BROADCAST_TO_TARGETS_FAILED]</code>, <code data-start="1352" data-end="1376">[BROADCAST_TO_TARGETS]</code>) for better observability.</p>
</li>
<li data-start="1408" data-end="1493">
<p data-start="1410" data-end="1493">Updated JavaDoc to clearly differentiate between room and private message contexts.</p>
</li>
</ul>
</li>
</ul>
<hr data-start="1495" data-end="1498">
<h2 data-start="1500" data-end="1516">🧪 Unit Tests</h2>
<p data-start="1517" data-end="1581">Added <strong data-start="1523" data-end="1553">4 comprehensive test cases</strong> for <code data-start="1558" data-end="1580">broadcastToTargets()</code>:</p>
<ol data-start="1582" data-end="1831">
<li data-start="1582" data-end="1648">
<p data-start="1585" data-end="1648">✅ <strong data-start="1587" data-end="1613">Send formatted message</strong> to all valid sessions in a room.</p>
</li>
<li data-start="1649" data-end="1709">
<p data-start="1652" data-end="1709">✅ <strong data-start="1654" data-end="1678">Skip closed sessions</strong> but continue for valid ones.</p>
</li>
<li data-start="1710" data-end="1774">
<p data-start="1713" data-end="1774">✅ <strong data-start="1715" data-end="1737">Handle IOException</strong> gracefully when one session fails.</p>
</li>
<li data-start="1775" data-end="1831">
<p data-start="1778" data-end="1831">✅ <strong data-start="1780" data-end="1794">Do nothing</strong> when target session list is empty.</p>
</li>
</ol>
<p data-start="1833" data-end="1838">Plus:</p>
<ul data-start="1839" data-end="2018">
<li data-start="1839" data-end="1918">
<p data-start="1841" data-end="1918">🧩 Added <strong data-start="1850" data-end="1864">extra test</strong> for messages without <code data-start="1886" data-end="1894">roomId</code> or non-room contexts.</p>
</li>
<li data-start="1919" data-end="2018">
<p data-start="1921" data-end="2018">🧩 Added <strong data-start="1930" data-end="1960">null-session handling test</strong> to confirm stability when <code data-start="1987" data-end="2004">SessionRegistry</code> returns null.</p>
</li>
</ul>
<p data-start="2020" data-end="2053">All tests passed (<code data-start="2038" data-end="2051">exit code 0</code>).</p>
<hr data-start="2055" data-end="2058">
<h2 data-start="2060" data-end="2085">🎯 Acceptance Criteria</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Requirement | Status | Description
-- | -- | --
Broadcast to specific sessions | ✅ | Implemented via broadcastToTargets()
Session resolution via Registry | ✅ | Uses SessionRegistry.findSessionById()
Consistent room message format | ✅ | [roomId] sender: message applied uniformly
Robust error handling | ✅ | Skips invalid sessions, logs issues
Full unit test coverage | ✅ | Both happy-path and edge cases verified

</div></div>
<hr data-start="2558" data-end="2561">
<h2 data-start="2563" data-end="2574">🧾 Notes</h2>
<ul data-start="2575" data-end="2780">
<li data-start="2575" data-end="2642">
<p data-start="2577" data-end="2642">No breaking changes to existing global or room broadcast logic.</p>
</li>
<li data-start="2643" data-end="2713">
<p data-start="2645" data-end="2713">Code merged cleanly with task <strong data-start="2675" data-end="2710">US-6.5 (Room Broadcast Feature)</strong>.</p>
</li>
<li data-start="2714" data-end="2780">
<p data-start="2716" data-end="2780">Safe for integration and deployment — fully backward compatible.</p></li></ul><!--EndFragment-->
</body>
</html>