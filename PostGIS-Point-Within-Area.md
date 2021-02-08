[Up](https://github.com/gecko-8/devwiki/wiki/PostgreSQL)  

```
select *
from "Table_Name"
where ST_Contains(
	"Table_Name"."Area_Column",
	st_pointfromtext('POINT(-114.023309 50.86291)', 0) 
)
```
