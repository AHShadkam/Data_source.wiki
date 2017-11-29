# part name and info (TERADATA)
``` sql
SELECT	prd_gro_id, spp_id, orb_itm_id, Item_son, Item_cost, Item_Lawson_price,
		itm_id, mst_prt_ds, prt_sold_fl, manufacturer, Web_price
FROM	HS_PERM_TBLS.MarketParts
where prd_gro_id = '0026'
AND orb_itm_id IN
('TIDEPOD','285785','W10721967')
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