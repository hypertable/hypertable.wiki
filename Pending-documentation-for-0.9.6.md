- issue 727: The hadoop DfsBroker now supports a new option to specify the path of the hdfs-site.xml

- issue 731: The streaming hadoop tool now supports new options:

          LIMIT
          CELL_LIMIT_PER_FAMILY
          RETURN_DELETES
          OFFSET
          CELL_OFFSET
          value regexp (hypertable.mapreduce.input.scan_spec.value_regexps)
          column_predicate "column = value" or "column =^ value" (hypertable.mapreduce.input.scan_spec.column_predicates)

- issue 736: send email if RangeServer is down


