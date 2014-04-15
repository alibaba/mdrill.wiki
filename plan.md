<h1>版本开发计划</h1>
<ul>
<li> version 0.18:<br>

修正已知BUG</li>
<li> version 0.19:<br>

离线模式：基于replication形式的HA</li>
<li> version 0.20:

<br>提供实时的INSERT，接入基于流方式的实时数据源.
<br>基本的实现方式为基于hdfs的binlog+checkpoint+内存buffer.
</li>


<li> version 0.21:

<br>提供实时的Update(update or add)，并支持线程安全的累加。用以支持计数和多个数据源JOIN到同一张表里。
<br>支持Delete.
<br>数据一致性采用最终一致性.
</li>


<li> version 0.22:

实时模式：基于replication形式的HA，通过hbase+editlog来实现多个replication之间的最终一致性
</li>

<li> version 0.23:
改善易用性
</li>
</ul>