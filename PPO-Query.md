# part name and info (TERADATA)
``` sql
SELECT	prd_gro_id, spp_id, orb_itm_id, Item_son, Item_cost, Item_Lawson_price,
		itm_id, mst_prt_ds, prt_sold_fl, manufacturer, Web_price
FROM	HS_PERM_TBLS.MarketParts
where prd_gro_id = '0026'
AND orb_itm_id IN
('TIDEPOD','285785','W10721967')
```