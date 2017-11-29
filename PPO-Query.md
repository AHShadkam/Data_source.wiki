# part name and info (TERADATA)
``` sql
SELECT	prd_gro_id, spp_id, orb_itm_id, Item_son, Item_cost, Item_Lawson_price,
		itm_id, mst_prt_ds, prt_sold_fl, manufacturer, Web_price
FROM	HS_PERM_TBLS.MarketParts
where prd_gro_id = '0026'
AND orb_itm_id IN
('TIDEPOD','285785','W10721967')
```
# FTC condition
``` sql
AND parts_all_inst_lst is not null 
AND [ftc_fl]  = 1
-- check that SO is completed
AND [SO_STS_CD] = 'CO'
-- check for PM checks
AND [PM_CHK_FL] != 'P'
-- check for recalls (the flag is not integer)
AND [recall_fl] is null
```

# 2nd Attempt complete
Be careful, to make sure a specific item is ordered, you need to 
``` sql
AND parts_all_inst_lst is not null 
AND [SO_STS_CD] = 'CO'
AND [ftc_fl]  is null
-- sth has been ordered
AND [cal_cd_15_cnt] > 0
AND [svc_atp_no] =2   
```

# Source _ source of appliance 
``` sql
with my_data as
(
SELECT A.mds_dm_ds,A.[SVC_UN_NO],A.[SO_NO], A.[parts_all_inst],A.[src_no],A.[bnd_nm],
     Split.a.value('.', 'VARCHAR(100)') AS Part_Ins  
 FROM  (SELECT [mds_dm_ds],[SVC_UN_NO],[SO_NO],[parts_all_inst],[src_no],[bnd_nm],
         CAST ('<M>' + REPLACE(parts_all_inst_lst, ',', '</M><M>') + '</M>' AS XML) AS String  
     FROM  [HSEngSvcs_Reports].[reports].[VIEW_AD_funnel] 
     WHERE mds_dm_ds = 'Refrigeration' 
     AND [STA_ACCTG_YR_MTH] >= 201601
     AND [STA_ACCTG_YR_MTH] <= 201612
     AND parts_all_inst_lst is not null 
     AND [SO_STS_CD] = 'CO'
     AND [ftc_fl]  is null
     AND [cal_cd_15_cnt] > 0
     AND [svc_atp_no] =2
     ) AS A CROSS APPLY String.nodes('/M') AS Split(a)
)
select Part_Ins,src_no,COUNT(1)
from my_data
where Part_Ins 
IN
(
'046-795-TCA35271201',
'046-795-TCA34649901',
'046-795-TCA35911902',
'046-795-ADJ73252225',
'046-795-ACG73645002'
) 
Group by Part_Ins,src_no
Having COUNT(1) > 100
order by Part_Ins,COUNT(1) DESC
```

# Model Decomp Attributes
Run this on TRYQAXHIBSQL1 server
``` sql
with my_data as
(
SELECT A.mds_dm_ds,A.[SVC_UN_NO],A.[SO_NO], A.[parts_all_inst],A.[src_no],A.[bnd_nm],A.[prd_mdl_no],
     Split.a.value('.', 'VARCHAR(100)') AS Part_Ins  
 FROM  (SELECT [mds_dm_ds],[SVC_UN_NO],[SO_NO],[parts_all_inst],[src_no],[bnd_nm],[prd_mdl_no],
         CAST ('<M>' + REPLACE(parts_all_inst_lst, ',', '</M><M>') + '</M>' AS XML) AS String  
     FROM  [HFDVXSQL3].[HSEngSvcs_Reports].[reports].[VIEW_AD_funnel] 
     WHERE mds_dm_ds = 'Refrigeration' 
     AND [STA_ACCTG_YR_MTH] >= 201601
     AND [STA_ACCTG_YR_MTH] <= 201612
     AND parts_all_inst_lst is not null 
     AND [SO_STS_CD] = 'CO'
     AND [ftc_fl]  is null
     AND [cal_cd_15_cnt] > 0
     AND [svc_atp_no] =2
     ) AS A CROSS APPLY String.nodes('/M') AS Split(a)
)
select my_data.part_Ins, model_attr_lu.attribute_name, model_attr_lu_val.Value, COUNT(1)
from my_data
Inner Join [Source_data].[reports].[TBL_MDLDCP_model_decomp] as dcmp
ON my_data.prd_mdl_no = dcmp.raw_model_no
Inner Join [source_data].[reports].[TBL_MDLDCP_model] as model
ON dcmp.model_id = model.model_id
Inner Join [source_data].[reports].[TBL_MDLDCP_model_attributes] as model_attr
ON model.model_id = model_attr.model_id
Inner Join [source_data].[reports].[TBL_MDLDCP_model_attributes_lu] as model_attr_lu
ON model_attr.attr_lu_id = model_attr_lu.model_attr_lu_id
Inner Join [source_data].[reports].[TBL_MDLDCP_model_attributes_lu_val] as model_attr_lu_val
ON model_attr.model_attr_lu_val_id = model_attr_lu_val.model_attr_lu_val_id

where Part_Ins 
IN
(
'046-795-TCA35271201',
'046-795-TCA34649901',
'046-795-TCA35911902',
'046-795-ADJ73252225',
'046-795-ACG73645002'
) 
and model_attr_lu.attribute_name IN
(
'Profile',
'Dispenser',
'Icemaker',
'IceBinLocation',
'Controls',
'Evaporator',
'SealedSystemType',
'CompressorType',
'Condenser',
'CubicFt',
'DefrostType',
'WaterFilterType'
)
Group by my_data.part_Ins, model_attr_lu.attribute_name, model_attr_lu_val.Value
Order by my_data.part_Ins, model_attr_lu.attribute_name

```