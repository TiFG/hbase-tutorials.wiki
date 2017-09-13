
## Maven依赖
```
    <dependency>
      <groupId>org.apache.hbase</groupId>
      <artifactId>hbase-client</artifactId>
      <version>1.2.5</version>
    </dependency>
```

## 快速入门

### 1. 创建连接
```
    Configuration config = HBaseConfiguration.create();
    Connection connection = ConnectionFactory.createConnection(config);
```
或者：
```
    public static final String HBASE_CONFIGURATION_ZOOKEEPER_QUORUM = "hbase.zookeeper.quorum";
    public static final String HBASE_CONFIGURATION_ZOOKEEPER_CLIENT_PORT = "hbase.zookeeper.property.clientPort";

    Configuration config = HBaseConfiguration.create();
    config.set(HBASE_CONFIGURATION_ZOOKEEPER_QUORUM, quorum);
    config.set(HBASE_CONFIGURATION_ZOOKEEPER_CLIENT_PORT, port);
    Connection connection = ConnectionFactory.createConnection(config);
```
### 2. put操作
```
    Configuration config = HBaseConfiguration.create();
    Connection connection = ConnectionFactory.createConnection(config);
    try {
        Table table = connection.getTable(TableName.valueOf("user"));
        try {
            //put
            Put p = new Put(Bytes.toBytes("rowKey1"));
            p.add(Bytes.toBytes("cf"), Bytes.toBytes("name"), Bytes.toBytes("Some Value"));
            table.put(p);
            // Close your table and cluster connection.
        } finally {
            if (table != null)
                table.close();
            }
    } finally {
        connection.close();
    }
```

### 3. get操作
```
    //get
    Get g = new Get(Bytes.toBytes("rowKey1"));
    Result r = table.get(g);
    byte[] value = r.getValue(Bytes.toBytes("cf"),
			Bytes.toBytes("name"));

    String valueStr = Bytes.toString(value);
	System.out.println("GET: " + valueStr);
```

### 4. scan操作
```
    //scan
    Scan s = new Scan();
    s.addColumn(Bytes.toBytes("cf"), Bytes.toBytes("name"));
    ResultScanner scanner = table.getScanner(s);
    try {
        // Scanners return Result instances.
        // Now, for the actual iteration. One way is to use a while loop like so:
        for (Result rr = scanner.next(); rr != null; rr = scanner.next()) {
            // print out the row we found and the columns we were looking for
            System.out.println("Found row: " + rr);
        }

        // The other approach is to use a foreach loop. Scanners are iterable!
	// for (Result rr : scanner) {
	//   System.out.println("Found row: " + rr);
	// }
    } finally {
        // Make sure you close your scanners when you are done!
        // Thats why we have it inside a try/finally clause
        scanner.close();
    }
```

### 5. 删除
```
    //删除表中的数据
    public void deleteTable(Connection connection, TableName tableName) throws IOException {
        Admin admin = null;
        try {
            admin = connection.getAdmin();
            if (admin.tableExists(tableName)) {
                //必须先disable, 再delete
                admin.disableTable(tableName);
                admin.deleteTable(tableName);
            }
        } finally {
            if(admin!=null) {
                admin.close();
            }
        }
    }
```

### 完整示例代码
```
package com.mindflow.hbase.tutorials.crud;

import java.io.IOException;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.hbase.HBaseConfiguration;
import org.apache.hadoop.hbase.TableName;
import org.apache.hadoop.hbase.client.Connection;
import org.apache.hadoop.hbase.client.ConnectionFactory;
import org.apache.hadoop.hbase.client.Get;
import org.apache.hadoop.hbase.client.Table;
import org.apache.hadoop.hbase.client.Put;
import org.apache.hadoop.hbase.client.Result;
import org.apache.hadoop.hbase.client.ResultScanner;
import org.apache.hadoop.hbase.client.Scan;
import org.apache.hadoop.hbase.util.Bytes;

/**
 * https://hbase.apache.org/1.2/apidocs/org/apache/hadoop/hbase/client/package-summary.html
 * @author Ricky Fung
 */
public class HBaseGuideClient {
    public static void main(String[] args) throws IOException {

        Configuration config = HBaseConfiguration.create();
        Connection connection = ConnectionFactory.createConnection(config);
        try {
            Table table = connection.getTable(TableName.valueOf("user"));
            try {
                //put
                Put p = new Put(Bytes.toBytes("rowKey1"));
                p.add(Bytes.toBytes("cf"), Bytes.toBytes("name"), Bytes.toBytes("Some Value"));
                table.put(p);

                //get
                Get g = new Get(Bytes.toBytes("rowKey1"));
                Result r = table.get(g);
                byte[] value = r.getValue(Bytes.toBytes("cf"),
                        Bytes.toBytes("name"));

                String valueStr = Bytes.toString(value);
                System.out.println("GET: " + valueStr);

                //scan
                Scan s = new Scan();
                s.addColumn(Bytes.toBytes("cf"), Bytes.toBytes("name"));
                ResultScanner scanner = table.getScanner(s);
                try {
                    // Scanners return Result instances.
                    // Now, for the actual iteration. One way is to use a while loop like so:
                    for (Result rr = scanner.next(); rr != null; rr = scanner.next()) {
                        // print out the row we found and the columns we were looking for
                        System.out.println("Found row: " + rr);
                    }

                    // The other approach is to use a foreach loop. Scanners are iterable!
                    // for (Result rr : scanner) {
                    //   System.out.println("Found row: " + rr);
                    // }
                } finally {
                    // Make sure you close your scanners when you are done!
                    // Thats why we have it inside a try/finally clause
                    scanner.close();
                }
                // Close your table and cluster connection.
            } finally {
                if (table != null)
                    table.close();
            }
        } finally {
            connection.close();
        }
    }
}
```

## 参考资料
[Data Model](https://hbase.apache.org/book.html#datamodel) <br>
[API Docs](https://hbase.apache.org/1.2/apidocs/org/apache/hadoop/hbase/client/package-summary.html)

