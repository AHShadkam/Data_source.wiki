# MySQL prod
Tryphsmysql1.intra.searshc.com  
port: 3372

# MySQL test 
Host: ustrydevmysql1.kih.kmart.com       
Port: 3306

# QA MS SERVER
TRYQAXHIBSQL1  
[Source_data]

# MySQL Query
``` SQL
SELECT
dcmp.raw_model_no,
model.model_no,
model.div_no,
model.source_no,
brand_lu.brand_name,domain_lu.domain_name,
model.product_type, model.item_no,model.partial,
model_attr.attr_lu_id,model_attr.model_attr_lu_val_id,
model_attributes_lu.attribute_name,
model_attributes_lu_val.value
FROM advdiag.model_decomp as dcmp
Inner join advdiag.model AS model
ON dcmp.model_id = model.model_id
Inner Join advdiag.brand_lu as brand_lu
ON model.brand_id = brand_lu.brand_id
Inner Join advdiag.domain_lu as domain_lu
ON model.domain_id = domain_lu.domain_id
Inner Join advdiag.model_attributes as model_attr
ON model.model_id = model_attr.model_id
Inner Join advdiag.model_attributes_lu as model_attributes_lu
ON model_attr.attr_lu_id = model_attributes_lu.model_attr_lu_id
Inner Join advdiag.model_attributes_lu_val as model_attributes_lu_val
ON model_attr.model_attr_lu_val_id = model_attributes_lu_val.model_attr_lu_val_id
where dcmp.raw_model_no = "11027042602"
```
# QA Server Query
this query will show all the attributes for specific item_no
```sql
SELECT model_attributes_lu.attribute_name,model_attributes_lu_val.value
from  [source_data].[reports].[TBL_MDLDCP_model] as model
Inner Join [source_data].[reports].[TBL_MDLDCP_model_attributes] as model_attr
ON model.model_id = model_attr.model_id
Inner Join [source_data].[reports].[TBL_MDLDCP_model_attributes_lu] as model_attributes_lu
ON model_attr.attr_lu_id = model_attributes_lu.model_attr_lu_id
Inner Join [source_data].[reports].[TBL_MDLDCP_model_attributes_lu_val] as model_attributes_lu_val
ON model_attr.model_attr_lu_val_id = model_attributes_lu_val.model_attr_lu_val_id
Where model.div_no = '026'
and model.source_no = '417'
and model.item_no = '41122'
```
