SQL Server :

`select count(*) from FeedItems fi inner join FeedData fd on fi.FeedDataId = fd.FeedDataId`
`where fd.FeedDataId between 849352 and 930062`

`select count(*) from FeedData where FeedDataId between 848875 and 930087`

/************************* INSERT INTO ***********************************/

`select fi.* into FeedItems_1 from FeedItems fi inner join FeedData fd on fi.FeedDataId = fd.FeedDataId`
`where fd.FeedDataId between 849352 and 930062`

`select * into FeedData_1 from FeedData where FeedDataId between 848875 and 930087`

/************************ TRUNCATE & DROP FORIEGN KEY *******************/

`truncate table FeedItems`

`ALTER TABLE UserActionTracker DROP CONSTRAINT FK_UserActionTracker_FeedItems_FeedItemId`

`ALTER TABLE FeedItems DROP CONSTRAINT FeedItems$FK_FeedItems_FeedData_FeedDataId;`

`truncate table FeedData`


/************************* INSERT INTO DB ******************************/

`insert into FeedItems select * from FeedItems_1`

`SET IDENTITY_INSERT dbo.FeedItems ON`
`GO`
`insert into FeedItems(FeedItemId,Title,Category,Href,PublishDate,Author,UniqueGuidIdentifier,[Source],FeedDataId,ImageUrl,Language,ClusterId) select FeedItemId,Title,Category,Href,PublishDate,Author,UniqueGuidIdentifier,[Source],FeedDataId,ImageUrl,Language,ClusterId from FeedItems_1`
`GO`
`SET IDENTITY_INSERT dbo.FeedItems OFF`

`SET IDENTITY_INSERT dbo.FeedData ON`
`GO`
`insert into FeedData(FeedDataId,InputJson,Link,PublishDate,Language,LastBuildDate,FeedType,Title) select FeedDataId,InputJson,Link,PublishDate,Language,LastBuildDate,FeedType,Title from FeedData_1`
`GO`
`SET IDENTITY_INSERT dbo.FeedData OFF`

/************************** ADD FORIEGN KEY CONSTRAINT BACK *****************/

`ALTER TABLE FeedItems ADD CONSTRAINT FeedItems$FK_FeedItems_FeedData_FeedDataId FOREIGN KEY (FeedDataId) REFERENCES FeedData(FeedDataId)`

`ALTER TABLE UserActionTracker ADD CONSTRAINT FK_UserActionTracker_FeedItems_FeedItemId FOREIGN KEY (FeedItemId) REFERENCES FeedItems(FeedItemId)`

/********************************* TO CHECK THE SIZE AND ROWS OF EACH TABLE ***************************/

SELECT
s.Name AS SchemaName,
t.Name AS TableName,
p.rows AS RowCounts,
CAST(ROUND((SUM(a.used_pages) / 128.00), 2) AS NUMERIC(36, 2)) AS Used_MB,
CAST(ROUND((SUM(a.total_pages) - SUM(a.used_pages)) / 128.00, 2) AS NUMERIC(36, 2)) AS Unused_MB,
CAST(ROUND((SUM(a.total_pages) / 128.00), 2) AS NUMERIC(36, 2)) AS Total_MB
FROM sys.tables t
INNER JOIN sys.indexes i ON t.OBJECT_ID = i.object_id
INNER JOIN sys.partitions p ON i.object_id = p.OBJECT_ID AND i.index_id = p.index_id
INNER JOIN sys.allocation_units a ON p.partition_id = a.container_id
INNER JOIN sys.schemas s ON t.schema_id = s.schema_id
GROUP BY t.Name, s.Name, p.Rows
ORDER BY s.Name, t.Name

