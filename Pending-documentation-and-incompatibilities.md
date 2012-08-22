## 0.9.6.0

- SerializedCellsWriter/Reader for C++ and Java: has a new protocol supporting row "compression"

- issue 727: The hadoop DfsBroker now supports a new option to specify the path of the hdfs-site.xml

- issue 775: new dependency to libedit (libedit-devel)

- issue 783: new option to set the disk limit (Hypertable.Master.DiskThreshold.Percentage)

        i32()->default_value(90),
        Stop assigning ranges to RangeServers if disk usage is above this threshold

## 0.9.6.2

- issue 731: streaming mapreduce now supports new options:
          LIMIT
          CELL_LIMIT_PER_FAMILY
          RETURN_DELETES
          OFFSET
          CELL_OFFSET
          value regexp (hypertable.mapreduce.input.scan_spec.value_regexps)
          column_predicate "column = value" or "column =^ value" (hypertable.mapreduce.input.scan_spec.column_predicates)

- issue 921: streaming mapreduce now supports new options:
          hypertable.mapreduce.input.no_escape

## 0.9.7.0 (beta)

- issue 736: send email if RangeServer is down

- Failover:

        Hypertable.Failover.GracePeriod needs documentation
            default value is 3 mins - 30 seconds is also enough?
        remove these??
            Hyperspace.KeepAlive.Interval=30000
            Hyperspace.Lease.Interval=1000000
            Hyperspace.GracePeriod=200000

