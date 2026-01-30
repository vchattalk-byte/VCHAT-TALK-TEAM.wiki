<html>
<body>
<!--StartFragment--><h1 data-start="0" data-end="35">US-6.4: ChatService Routing Logic</h1>
<h2 data-start="37" data-end="48">Overview</h2>
<p data-start="49" data-end="195">This user story centralizes <strong data-start="77" data-end="102">message routing logic</strong> inside <code data-start="110" data-end="123">ChatService</code>, using the <strong data-start="135" data-end="154">session Context</strong> to determine how messages are delivered.</p>
<p data-start="197" data-end="473">Instead of scattering routing decisions across multiple components, <code data-start="265" data-end="278">ChatService</code> becomes the single entry point responsible for selecting the routing strategy while <strong data-start="363" data-end="429">registries remain responsible only for data storage and lookup</strong>, maintaining proper separation of concerns.</p>
<p data-start="475" data-end="557">This refactoring improves maintainability, scalability, and service-layer clarity.</p>
<hr data-start="559" data-end="562">
<h2 data-start="564" data-end="577">User Story</h2>
<p data-start="578" data-end="780"><strong data-start="578" data-end="604">As a backend developer</strong>,<br data-start="605" data-end="608">
I want ChatService to route messages based on the sender’s session context,<br data-start="683" data-end="686">
so that routing logic is centralized while registries remain responsible only for data access.</p>
<hr data-start="782" data-end="785">
<h2 data-start="787" data-end="812">Functional Description</h2>
<h3 data-start="814" data-end="839">Context-Based Routing</h3>
<p data-start="840" data-end="918">Message routing is determined by the sender's context stored in <code data-start="904" data-end="917">UserSession</code>.</p>
<p data-start="920" data-end="933">Routing flow:</p>
<pre class="overflow-visible! px-0!" data-start="935" data-end="1429"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-type">UserSession</span></span><span> </span><span><span class="hljs-variable">sender</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> userRegistry.getSession(sessionId);

</span><span><span class="hljs-keyword">switch</span></span><span> (sender.getContext()) {
    </span><span><span class="hljs-keyword">case</span></span><span> PRIVATE -&gt; {
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">target</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> privateChatRegistry.getTarget(sessionId);
        handlePrivateMessage(sender, message, target);
    }
    </span><span><span class="hljs-keyword">case</span></span><span> ROOM -&gt; {
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">roomId</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> roomRegistry.getRoomOfSession(sessionId).orElseThrow();
        handleRoomMessage(sender, message, roomId);
    }
    </span><span><span class="hljs-keyword">case</span></span><span> GLOBAL -&gt; 
        broadcastService.broadcast(message, sender.getSession());
}
</span></span></code></div></div></pre>
<p data-start="1431" data-end="1489">The routing decision occurs entirely within <code data-start="1475" data-end="1488">ChatService</code>.</p>
<hr data-start="1491" data-end="1494">
<h3 data-start="1496" data-end="1521">Room Message Handling</h3>
<p data-start="1522" data-end="1563">Room message routing follows these steps:</p>
<ol data-start="1565" data-end="1665">
<li data-start="1565" data-end="1606">
<p data-start="1568" data-end="1606">Fetch room members via <code data-start="1591" data-end="1605">roomRegistry</code>.</p>
</li>
<li data-start="1607" data-end="1665">
<p data-start="1610" data-end="1665">Delegate actual message delivery to <code data-start="1646" data-end="1664">BroadcastService</code>.</p>
</li>
</ol>
<p data-start="1667" data-end="1684">Example behavior:</p>
<pre class="overflow-visible! px-0!" data-start="1686" data-end="1741"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span>handleRoomMessage(sender, message, roomId);
</span></span></code></div></div></pre>
<p data-start="1743" data-end="1754">Internally:</p>
<ul data-start="1755" data-end="1871">
<li data-start="1755" data-end="1822">
<p data-start="1757" data-end="1822">Retrieve room members using <code data-start="1785" data-end="1822">roomRegistry.getRoomMembers(roomId)</code></p>
</li>
<li data-start="1823" data-end="1871">
<p data-start="1825" data-end="1871">Pass result to <code data-start="1840" data-end="1858">BroadcastService</code> for delivery</p>
</li>
</ul>
<hr data-start="1873" data-end="1876">
<h3 data-start="1878" data-end="1912">Separation of Responsibilities</h3>
<p data-start="1913" data-end="1937">The refactoring ensures:</p>
<ul data-start="1939" data-end="2072">
<li data-start="1939" data-end="1979">
<p data-start="1941" data-end="1979"><strong data-start="1941" data-end="1956">ChatService</strong> handles routing logic.</p>
</li>
<li data-start="1980" data-end="2023">
<p data-start="1982" data-end="2023"><strong data-start="1982" data-end="1996">Registries</strong> provide state lookup only.</p>
</li>
<li data-start="2024" data-end="2072">
<p data-start="2026" data-end="2072"><strong data-start="2026" data-end="2046">BroadcastService</strong> handles message delivery.</p>
</li>
</ul>
<p data-start="2074" data-end="2129">This follows <strong data-start="2087" data-end="2128">Single Responsibility Principle (SRP)</strong>.</p>
<hr data-start="2131" data-end="2134">
<h2 data-start="2136" data-end="2158">Acceptance Criteria</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Scenario | Given | When | Then
-- | -- | -- | -- | --
AC1 | Context-based routing | A session has a defined context | Message is routed | Routing depends on UserSession.getContext()
AC2 | Registry responsibility | Routing occurs | Data is required | Registries are used only for data retrieval
AC3 | Private routing | Context is PRIVATE | Message is sent | Message routes only to selected private target
AC4 | Room routing | Context is ROOM | Message is sent | Message routes to room members
AC5 | Global routing | Context is GLOBAL | Message is sent | Message is broadcast globally
AC6 | Room message handling | Room routing triggered | Members are needed | Members fetched from roomRegistry
AC7 | Broadcast delegation | Messages are delivered | Delivery occurs | Delivery delegated to BroadcastService
AC8 | Service responsibility | Routing logic exists | Implementation complete | ChatService owns routing logic

</div></div>
<hr data-start="3140" data-end="3143">
<h2 data-start="3145" data-end="3160">Out of Scope</h2>
<ul data-start="3161" data-end="3295">
<li data-start="3161" data-end="3184">
<p data-start="3163" data-end="3184">Command parsing logic</p>
</li>
<li data-start="3185" data-end="3220">
<p data-start="3187" data-end="3220">Registry internal implementations</p>
</li>
<li data-start="3221" data-end="3258">
<p data-start="3223" data-end="3258">Message persistence or chat history</p>
</li>
<li data-start="3259" data-end="3295">
<p data-start="3261" data-end="3295">Authorization or permission checks</p>
</li>
</ul>
<hr data-start="3297" data-end="3300">
<h2 data-start="3302" data-end="3310">Notes</h2>
<ul data-start="3311" data-end="3560" data-is-last-node="" data-is-only-node="">
<li data-start="3311" data-end="3403">
<p data-start="3313" data-end="3403">This change prepares the service layer for future routing modes (rooms, groups, channels).</p>
</li>
<li data-start="3404" data-end="3489">
<p data-start="3406" data-end="3489">Adding new contexts should only require extending routing logic inside ChatService.</p>
</li>
<li data-start="3490" data-end="3560" data-is-last-node="">
<p data-start="3492" data-end="3560" data-is-last-node="">Registries must remain free of routing logic to maintain modularity.</p></li></ul><!--EndFragment-->
</body>
</html>