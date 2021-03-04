# 生成awr报告
1.切换到oracle用户并进入oracle目录（该目录疑似ORACLE_HOME的变量目录）如
oracle@NKG1000019141：/opt/oracle/product/11gR2/db/rdbms/admin>
***
2.使用sqlplus / as sysdba后执行
   SQL> @awrrpt.sql
3。根据提示选择对应的参数
	Current Instance
	~~~~~~~~~~~~~~~~
	 
	   DB Id    DB Name      Inst Num Instance
	----------- ------------ -------- ------------
	  493204446 SDPDB               1 sdpdb
	 
	 
	Specify the Report Type
	~~~~~~~~~~~~~~~~~~~~~~~
	Would you like an HTML report, or a plain text report?
	Enter 'html' for an HTML report, or 'text' for plain text
	Defaults to 'html'
	Enter value for report_type： html
	 
	Type Specified：                  html
	 
	 
	Instances in this Workload Repository schema
	~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
	 
	   DB Id     Inst Num DB Name      Instance     Host
	------------ -------- ------------ ------------ ------------
	* 493204446         1 SDPDB        sdpdb        NKG100001914
	                                                1
	 
	Using  493204446 for database Id
	Using          1 for instance number
	 
	 
	Specify the number of days of snapshots to choose from
	~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
	Entering the number of days (n) will result in the most recent
	(n) days of snapshots being listed。  Pressing <return> without
	specifying a number lists all completed snapshots。
	 
	 
	Enter value for num_days： 1
	 
	Listing the last day's Completed Snapshots
	 
	                                                        Snap
	Instance     DB Name        Snap Id    Snap Started    Level
	------------ ------------ --------- ------------------ -----
	sdpdb        SDPDB             3877 05 May 2015 00：00      1
	                               3878 05 May 2015 00：30      1
	                               3879 05 May 2015 01：00      1
	                               3880 05 May 2015 01：30      1
	                               3881 05 May 2015 02：00      1
	                               3882 05 May 2015 02：30      1
	                               3883 05 May 2015 03：01      1
	                               3884 05 May 2015 03：30      1
	                               3885 05 May 2015 04：00      1
	                               3886 05 May 2015 04：30      1
	                               3887 05 May 2015 05：00      1
	                               3888 05 May 2015 05：30      1
	                               3889 05 May 2015 06：00      1
	                               3890 05 May 2015 06：30      1
	                               3891 05 May 2015 07：00      1
	                               3892 05 May 2015 07：30      1
	                               3893 05 May 2015 08：00      1
	                               3894 05 May 2015 08：30      1
	                               3895 05 May 2015 09：00      1
	                               3896 05 May 2015 09：30      1
	                               3897 05 May 2015 10：00      1
	                               3898 05 May 2015 10：30      1
	 
	 
	 
	Specify the Begin and End Snapshot Ids
	~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
	Enter value for begin_snap： 3897
	Begin Snapshot Id specified： 3897
	 
	Enter value for end_snap： 3898
	End   Snapshot Id specified： 3898
	 
	 
	 
	Specify the Report Name
	~~~~~~~~~~~~~~~~~~~~~~~
	The default report file name is awrrpt_1_3897_3898。html。  To use this name,
	press <return> to continue, otherwise enter an alternative。
	 
	Enter value for report_name： huangkuan_awr2（这里不要自己命令了，直接回车键用默认的，我lisx试了一下自己命名会生成一个lst文件，打不开。）
	 
	Using the report name huangkuan_awr2
	
# 高水位概念
ORACLE在逻辑存储上分4个粒度：表空间，段，区和块：
 (1)块：是粒度最小的存储单位，现在标准的块大小是8K，ORACLE每一次I/O操作也是按块来操作的，也就是说当ORACLE从数据文件读数据时，是读取多少个块，而不是多少行。
 (2)区：由一系列相邻的块而组成，这也是ORACLE空间分配的基本单位，举个例子来说，我们创建一个表PM_USER时，先ORACLE会分配一区的空间给这个表，随着不断的INSERT数据到PM_USER，原来的这个区容不下插入的数据时，ORACLE是以区为单位进行扩展的，也就是说再分配多少个区给PM_USER，而不是多少个块。
 (3) 段：是由一系列的区所组成，一般来说，当创建一个对象时(表，索引)，就会分配一个段给这个对象。所以从某种意义上来说，段就是某种特定的数据。如 CREATE TABLE PM_USER，这个段就是数据段，而CREATE INDEX ON PM_USER(NAME)，ORACLE同样会分配一个段给这个索引，但这是一个索引段了。查询段的信息可以通过数据字典： SELECT * FROM USER_SEGMENTS来获得。
(4)表空间：包含段，区及块。表空间的数据物理上储存在其所在的数据文件中。一个数据库至少要有一个表空间。
OK，我们现在回到HWM上来，那么，什么是高水位标记呢?这就跟ORACLE的段空间管理相关了。
