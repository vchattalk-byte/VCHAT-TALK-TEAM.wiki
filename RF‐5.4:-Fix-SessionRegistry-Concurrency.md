<html>
<body>
<!--StartFragment--><h1 data-start="49" data-end="94"><strong data-start="51" data-end="94">RF-5.4: Fix SessionRegistry Concurrency</strong></h1>
<h2 data-start="96" data-end="107">Overview</h2>
<p data-start="108" data-end="355">This requirement introduces a <strong data-start="138" data-end="174">critical performance improvement</strong> in the chat server by removing all usages of the <code data-start="224" data-end="238">synchronized</code> keyword in <code data-start="250" data-end="267">SessionRegistry</code> and replacing them with <strong data-start="292" data-end="354">lock-free concurrent data structures and atomic operations</strong>.</p>
<p data-start="357" data-end="582">The current implementation forces operations such as user registration to execute sequentially under global locking, preventing the system from meeting <strong data-start="509" data-end="544">NFR-01 concurrency requirements</strong> (support for 2000+ concurrent users).</p>
<p data-start="584" data-end="746">After this change, registration and session operations will run <strong data-start="648" data-end="670">truly concurrently</strong>, eliminating global object locking and significantly improving scalability.</p>
<hr data-start="748" data-end="751">
<h2 data-start="753" data-end="778">Functional Description</h2>
<h3 data-start="780" data-end="817">Removal of Global Synchronization</h3>
<p data-start="818" data-end="895">All usages of <code data-start="832" data-end="846">synchronized</code> in <code data-start="850" data-end="867">SessionRegistry</code> must be removed, including:</p>
<ul data-start="897" data-end="1001">
<li data-start="897" data-end="931">
<p data-start="899" data-end="931">Synchronized method declarations</p>
</li>
<li data-start="932" data-end="962">
<p data-start="934" data-end="962">Explicit synchronized blocks</p>
</li>
<li data-start="963" data-end="1001">
<p data-start="965" data-end="1001">Any implicit global locking patterns</p>
</li>
</ul>
<p data-start="1003" data-end="1066">No method should rely on object-level locking after the change.</p>
<hr data-start="1068" data-end="1071">
<h3 data-start="1073" data-end="1104">Concurrent Collection Usage</h3>
<p data-start="1105" data-end="1245">All shared state collections in <code data-start="1137" data-end="1154">SessionRegistry</code> must use <code data-start="1164" data-end="1183">ConcurrentHashMap</code> to enable thread-safe concurrent access without global locks.</p>
<p data-start="1247" data-end="1283">The following mappings are required:</p>
<ul data-start="1285" data-end="1389">
<li data-start="1285" data-end="1308">
<p data-start="1287" data-end="1308"><code data-start="1287" data-end="1308">sessionId → Session</code></p>
</li>
<li data-start="1309" data-end="1333">
<p data-start="1311" data-end="1333"><code data-start="1311" data-end="1333">sessionId → username</code></p>
</li>
<li data-start="1334" data-end="1358">
<p data-start="1336" data-end="1358"><code data-start="1336" data-end="1358">username → sessionId</code></p>
</li>
<li data-start="1359" data-end="1389">
<p data-start="1361" data-end="1389"><code data-start="1361" data-end="1389">sessionId → targetUsername</code></p>
</li>
</ul>
<p data-start="1391" data-end="1442">All maps must support concurrent read/write access.</p>
<hr data-start="1444" data-end="1447">
<h3 data-start="1449" data-end="1473">Atomic State Updates</h3>
<p data-start="1474" data-end="1584">Operations modifying registry state must rely on atomic operations provided by <code data-start="1553" data-end="1572">ConcurrentHashMap</code>, including:</p>
<ul data-start="1586" data-end="1657">
<li data-start="1586" data-end="1601">
<p data-start="1588" data-end="1601"><code data-start="1588" data-end="1601">putIfAbsent</code></p>
</li>
<li data-start="1602" data-end="1612">
<p data-start="1604" data-end="1612"><code data-start="1604" data-end="1612">remove</code></p>
</li>
<li data-start="1613" data-end="1633">
<p data-start="1615" data-end="1633"><code data-start="1615" data-end="1633">computeIfPresent</code></p>
</li>
<li data-start="1634" data-end="1645">
<p data-start="1636" data-end="1645"><code data-start="1636" data-end="1645">compute</code></p>
</li>
<li data-start="1646" data-end="1657">
<p data-start="1648" data-end="1657"><code data-start="1648" data-end="1657">replace</code></p>
</li>
</ul>
<p data-start="1659" data-end="1725">These operations guarantee thread safety without explicit locking.</p>
<hr data-start="1727" data-end="1730">
<h3 data-start="1732" data-end="1761">Lock-Free Read Operations</h3>
<p data-start="1762" data-end="1828">All read operations must be non-blocking and lock-free, including:</p>
<ul data-start="1830" data-end="1903">
<li data-start="1830" data-end="1847">
<p data-start="1832" data-end="1847">username lookup</p>
</li>
<li data-start="1848" data-end="1864">
<p data-start="1850" data-end="1864">session lookup</p>
</li>
<li data-start="1865" data-end="1887">
<p data-start="1867" data-end="1887">online status checks</p>
</li>
<li data-start="1888" data-end="1903">
<p data-start="1890" data-end="1903">target lookup</p>
</li>
</ul>
<p data-start="1905" data-end="1945">Reads should never wait for write locks.</p>
<hr data-start="1947" data-end="1950">
<h3 data-start="1952" data-end="1974">Performance Target</h3>
<p data-start="1975" data-end="1993">After refactoring:</p>
<ul data-start="1995" data-end="2162">
<li data-start="1995" data-end="2051">
<p data-start="1997" data-end="2051">Concurrent user registrations must execute in parallel</p>
</li>
<li data-start="2052" data-end="2105">
<p data-start="2054" data-end="2105">No operation should serialize through a global lock</p>
</li>
<li data-start="2106" data-end="2162">
<p data-start="2108" data-end="2162">Registration throughput must meet concurrency targets.</p>
</li>
</ul>
<hr data-start="2164" data-end="2167">
<h2 data-start="2169" data-end="2191">Acceptance Criteria</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Scenario | Given | When | Then
-- | -- | -- | -- | --
AC1 | Remove synchronized usage | SessionRegistry contains synchronized methods | Refactoring is complete | No synchronized keyword remains in any method
AC2 | Concurrent collections | Shared maps exist | Collections are replaced | All shared maps use ConcurrentHashMap
AC3 | Sessions storage | Session map exists | Migration completed | Map uses ConcurrentHashMap<String, Session>
AC4 | Username mapping | Username mapping exists | Migration completed | ConcurrentHashMap used
AC5 | Reverse mapping | Username-to-session mapping exists | Migration completed | ConcurrentHashMap used
AC6 | Target mapping | Target storage exists | Migration completed | ConcurrentHashMap used
AC7 | Registration operation | Multiple users register concurrently | tryRegisterUser() runs | putIfAbsent() is used atomically
AC8 | Target update | Target changes | setTarget() runs | Atomic operations update state safely
AC9 | Target removal | Target cleared | removeTarget() runs | Atomic operations remove state safely
AC10 | Lock-free reads | Multiple reads occur | Lookup methods run | No locking occurs
AC11 | No synchronized blocks | Class reviewed | Inspection done | No synchronized blocks remain
AC12 | Thread safety maintained | Concurrent operations occur | System runs | No race conditions appear
AC13 | Registration concurrency test | 100 users register concurrently | Test executes | Completion time < 100 ms
AC14 | Stress test stability | 1000 mixed operations run | Stress test executes | No deadlocks or race conditions
AC15 | Unit test coverage | Tests executed | Coverage measured | Concurrency scenarios fully covered
AC16 | Code review | Code submitted | Review completed | Approved
AC17 | Compilation | Build executed | Compilation runs | No errors occur

</div></div>
<hr data-start="4098" data-end="4101">
<h2 data-start="4103" data-end="4114">Subtasks</h2>
<ul data-start="4115" data-end="4461">
<li data-start="4115" data-end="4169">
<p data-start="4117" data-end="4169">Identify all synchronized methods in SessionRegistry</p>
</li>
<li data-start="4170" data-end="4222">
<p data-start="4172" data-end="4222">Replace Map implementations with ConcurrentHashMap</p>
</li>
<li data-start="4223" data-end="4255">
<p data-start="4225" data-end="4255">Implement atomic state updates</p>
</li>
<li data-start="4256" data-end="4286">
<p data-start="4258" data-end="4286">Remove synchronized keywords</p>
</li>
<li data-start="4287" data-end="4333">
<p data-start="4289" data-end="4333">Create concurrency unit tests (100+ threads)</p>
</li>
<li data-start="4334" data-end="4387">
<p data-start="4336" data-end="4387">Implement stress tests (1000 concurrent operations)</p>
</li>
<li data-start="4388" data-end="4419">
<p data-start="4390" data-end="4419">Verify performance benchmarks</p>
</li>
<li data-start="4420" data-end="4461">
<p data-start="4422" data-end="4461">Conduct code review and obtain approval</p>
</li>
</ul>
<hr data-start="4463" data-end="4466">
<h2 data-start="4468" data-end="4489">Definition of Done</h2>
<ul data-start="4490" data-end="4674">
<li data-start="4490" data-end="4525">
<p data-start="4492" data-end="4525">All synchronized keywords removed</p>
</li>
<li data-start="4526" data-end="4577">
<p data-start="4528" data-end="4577">ConcurrentHashMap used for all shared collections</p>
</li>
<li data-start="4578" data-end="4602">
<p data-start="4580" data-end="4602">Concurrency tests pass</p>
</li>
<li data-start="4603" data-end="4622">
<p data-start="4605" data-end="4622">Stress tests pass</p>
</li>
<li data-start="4623" data-end="4645">
<p data-start="4625" data-end="4645">Code review approved</p>
</li>
<li data-start="4646" data-end="4674">
<p data-start="4648" data-end="4674">Code compiles successfully</p></li></ul><!--EndFragment-->
</body>
</html>