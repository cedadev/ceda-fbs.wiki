``GET jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-1/_count``

``POST jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-2/file/_search``
``{``
   ``"fields": [``
      ``"_parent",``
      ``"_source"``
   ``],``
   ``"query": {``
      ``"bool": {``
         ``"must": [``
            ``{``
               ``"wildcard": {``
                  ``"info.directory": "/badc/hadcm3/data/PRECIS/old/HadCM3Q8/aexsj/monthly/aexsj_01207"``
               ``}``
            ``}``
         ``],         ``
         ``"must_not": [],``
         ``"should": []``
      ``}``
   ``},``
   ``"from": 0,``
   ``"size": 5,``
   ``"sort": [],``
   ``"aggs": {},``
   ``"version": true``
``}``

``GET jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-2/_count``

``POST jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-1/_search``
``{``
    ``"size": 100,``
   ``"query": {``
      ``"match_all": {}``
   ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-2/_search``
``{``
    ``"size": 100,``
   ``"query": {``
      ``"match_all": {}``
   ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-2/phenomenon/_search``
``{``
    ``"size": 100,``
   ``"query": {``
      ``"match_all": {}``
   ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-2/phenomenon/_search``
``{``
   ``"query": {``
      ``"bool": {``
         ``"must": [``
            ``{``
               ``"nested": {``
                  ``"path": "attributes",``
                  ``"query": {``
                     ``"bool": {``
                        ``"must": [``
                           ``{``
                              ``"term": {``
                                 ``"attributes.value": "temp"``
                              ``}``
                           ``}``
                        ``]``
                     ``}``
                  ``}``
               ``}``
            ``}``
         ``]``
      ``}``
   ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/ceda_archive_level_2/file/_search``
``{``
   ``"query": {``
      ``"match": {``
         ``"info.phenomena": "4252157214292354245"``
      ``}``
   ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/sentinel-2017-02-01/_count``

``POST jasmin-es1.ceda.ac.uk:9200/sentinel-2017-02-01/_search``

``POST jasmin-es1.ceda.ac.uk:9200/sentinel-2017-02-01/_search``
``{``
   ``"_source": [``
      ``"file"``
   ``],``
    ``"query": {``
        ``"match":{``
            ``"file.path": "2014"``
        ``}``
    ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/sentinel-2016-09-19/_search``
``{``
   ``"query": {``
      ``"match": {``
         ``"_id": "1ac5ebb96edb0592c1acbd5f316030f3bac636cc"``
      ``}``
   ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/sentinel-2016-09-19/_search``
``{``
   ``"query": {``
      ``"match": {``
         ``"misc.product_info.Name": "S1A_EW_GRDM_1SSH_20160920T203330_20160920T203434_013141_014DFB_AEB7"``
      ``}``
   ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/sentinel-2016-09-27/_search``
``{``
   ``"query": {``
      ``"match": {``
         ``"misc.product_info.Name": "S2A_OPER_PRD_MSIL1C_PDMC_20160330T170503_R085_V20160104T203522_20160104T203522"``
      ``}``
   ``}``
``}``

``PUT jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-2/_settings``
``{``
    ``"number_of_replicas": 0``
``}``

``PUT jasmin-es1.ceda.ac.uk:9200/ceda-di-testing/_settings``
``{``
    ``"index.routing.allocation.disable_allocation": false``
``}``

``PUT jasmin-es1.ceda.ac.uk:9200/ceda-archive-level-2/_settings``
``{``
    ``"index.routing.allocation.total_shards_per_node": 0``
``}``

``PUT jasmin-es1.ceda.ac.uk:9200/_settings``
``{``
    ``"index.routing.allocation.total_shards_per_node": 1``
``}``

``PUT jasmin-es1.ceda.ac.uk:9200/_settings``
``{``
    ``"number_of_replicas": 0``
``}``

``PUT jasm`in-es1.ceda.ac.uk:9200/_cluster/settings``
``{``
    ``"transient" : {``
        ``"cluster.routing.allocation.enable" : "all"``
    ``}``
``}``

``POST jasmin-es1.ceda.ac.uk:9200/sentinel/_search``
``{``
    ``"size": 3,``
   ``"query": {``
      ``"match_all": {}``
   ``}``
``}``

``GET jasmin-es1.ceda.ac.uk:9200/_cat/indices``