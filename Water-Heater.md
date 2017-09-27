FROM [HSEngSvcs_Reports].[reports].[VIEW_AD_funnel]  
WHERE [dom_dtl] = 'Water'  
AND [mds_dm_ds] = 'None'  
  AND   
  ( [MDS_CD] NOT LIKE '%WATERHEAT%'  
     OR [MDS_SP_CD] NOT LIKE '%WATERHEAT%'  
     OR [CIB_MDS_CD] NOT LIKE '%WATERHEAT%'  
     OR [MDS_CD] NOT LIKE '%WATHT%'  
     OR [MDS_SP_CD] NOT LIKE '%WATHT%'  
     OR [CIB_MDS_CD] NOT LIKE '%WATHT%'  
  )  
