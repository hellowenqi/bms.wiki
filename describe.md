administration

字段	类型	空	默认	注释
id	int(11)	否		编号
uid	int(11)	否		用户ID（外键）
address	varchar(255)	是	NULL	地址
level	tinyint(4)	否		机构级别（1-国家机构，2-省级机构，3-市级机构，4-普通机构）
province_code	int(6)	是	NULL	省编码
city_code	int(6)	是	NULL	市编码
location_code	int(6)	否		地区编码
name	varchar(100)	否		机构名称
status	tinyint(4)	否	2	状态（1-正常，2-未审核）
create_time	int(11)	否		创建时间
update_time	int(11)	否		更新时间
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
area

字段	类型	空	默认	注释
code	varchar(6)	否		
city_code	varchar(6)	否		
name	varchar(32)	否		
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	code	3144	A	否	
city

字段	类型	空	默认	注释
code	int(6)	否		
province_code	int(6)	否		
name	varchar(32)	否		
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	code	337	A	否	
material

字段	类型	空	默认	注释
id	int(11)	否		编号（成品ID）
title	varchar(50)	否		标题
description	varchar(255)	是	NULL	内容简介
length	int(11)	否		时长（单位秒）
size	int(11)	否		大小（单位M）
type	varchar(50)	是	NULL	类型
comment_code	varchar(50)	否		注释码
format	varchar(10)	否		格式
clear	varchar(50)	是	NULL	清晰度
caption	tinyint(4)	否		字幕（0-无，1-内嵌）
thumb	varchar(255)	是	NULL	封面图片地址
video	varchar(255)	是	NULL	视频地址
create_time	int(11)	否		创建时间
update_time	int(11)	否		更新时间
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
program

字段	类型	空	默认	注释
id	int(11)	否		编号
timebucket_id	int(11)	否		时段ID（外键）
create_time	int(11)	否		创建时间
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
PROGRAM_TIMEBUCKET	BTREE	否	否	timebucket_id	0	A	否	
program_material

字段	类型	空	默认	注释
id	int(11)	否		编号
pid	int(11)	否		节目ID（外键）
mid	int(11)	否		成品ID
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
PROGRAM_MATERIAL_PROGRAM	BTREE	否	否	pid	0	A	否	
PROGRAM_MATERIAL_MATERIAL	BTREE	否	否	mid	0	A	否	
province

字段	类型	空	默认	注释
code	int(6)	否		
name	varchar(32)	否		
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	code	34	A	否	
terminal

字段	类型	空	默认	注释
id	int(11)	否		编号
aid	int(11)	是	NULL	机构ID
terminal_no	varchar(50)	否		设备编号
disk	varchar(50)	否		硬盘编号
smart_card	varchar(50)	否		智能卡编号
factory	varchar(50)	是	NULL	出厂编号
cn	varchar(20)	是	NULL	wifi盒子4G卡号码
sn	varchar(20)	是	NULL	wifi盒子序列号
description	varchar(255)	是	NULL	设备描述
name	varchar(100)	是	NULL	设备名称
install_time	int(11)	是	NULL	安装日期
install_place	varchar(255)	是	NULL	安装地点
mac	varchar(20)	否		wifi盒子MAC地址
online	tinyint(4)	否	0	在线标识（0-离线，1-在线）
status	tinyint(4)	否	2	状态（1-正常，2-未激活）
create_time	int(11)	否		创建时间
update_time	int(11)	否		更新时间
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
terminal_material

字段	类型	空	默认	注释
id	int(11)	否		编号
tid	int(11)	否		设备ID
mid	int(11)	否		素材ID
status	tinyint(4)	否	2	状态（1-正常，2-无匹配）
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
TERMINAL_MATERIAL_TERMINAL	BTREE	否	否	tid	0	A	否	
TERMINAL_MATERIAL_MATERIAL	BTREE	否	否	mid	0	A	否	
timebucket

字段	类型	空	默认	注释
id	int(11)	否		编号
start_time	int(11)	否		开始时间
end_time	int(11)	否		结束时间
level	tinyint(4)	否		时段级别（1-国家，2-省，3-市，4-机构）
owner	int(11)	是	NULL	时段归属
start_date	int(11)	否		起始日期
end_date	int(11)	否		结束日期
create_time	int(11)	否		创建时间
update_time	int(11)	否		更新时间
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
user

字段	类型	空	默认	注释
id	int(11)	否		编号
username	varchar(255)	否		用户名
password	varchar(50)	否		密码
name	varchar(50)	是	NULL	真实姓名
phone	varchar(20)	是	NULL	电话
email	varchar(50)	是	NULL	邮箱
level	tinyint(4)	否		用户级别
description	varchar(255)	是	NULL	用户描述
create_time	int(11)	否		创建时间
update_time	int(11)	否		更新时间
索引

 没有已定义的索引！
键名	类型	唯一	紧凑	字段	基数	排序规则	空	注释
PRIMARY	BTREE	是	否	id	0	A	否	
UNIQUE_USERNAME	BTREE	是	否	username	0	A	否	