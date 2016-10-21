## Launching a cluster

1. Clone the project <https://github.com/dukedbgroup/harness>.

2. Follow the instructions in the `README` at the project home to set up EC2 packages.

3. Update `${HADOOP_EC2_HOME}/local_ec2_settings.sh`. Among other configurations, make the following changes:
  ```bash
FRAMEWORK_TYPE="ROBUS"
AMI_IMAGE_64="ami-e252628a" # for TPC-H support, use image "ami-992e9df2"
  ```

4. Launch a cluster with 1 master and N slaves using `${HADOOP_EC2_HOME}/hadoop-ec2 launch-cluster test-hadoop-cluster N`

5. Once all the nodes are joined, login to the master node by running `${HADOOP_EC2_HOME}/hadoop-ec2 login test-hadoop-cluster`

## Preparing the software

1. Run `./start_hadoop_on_slaves.sh`

2. Copy slave names.
   ```bash
   cp SLAVE_NAMES.txt $HADOOP_HOME/conf/slaves
   cp SLAVE_NAMES.txt $SPARK_HOME/conf/slaves
   ```

3. Make sure Hadoop and Spark are running. Restart both just to be sure. Hadoop webUI should be running on port 50030 while Spark should be showing at port 8080.

4. Set up Hive warehouse directories.

  ```bash
  $ $HADOOP_HOME/bin/hadoop fs -mkdir       /tmp
  $ $HADOOP_HOME/bin/hadoop fs -mkdir       /user/hive/warehouse
  $ $HADOOP_HOME/bin/hadoop fs -chmod g+w   /tmp
  $ $HADOOP_HOME/bin/hadoop fs -chmod g+w   /user/hive/warehouse
  ```

## Getting the data (Optional)

You could use ROBUS on any data stored in HDFS provided you configure `conf/datasets.xml` and `conf/zipfranks*.xml` files appropriately. To use the data we used instead, please follow the following three steps.

1. Set up your AWS credentials in Hadoop configuration `$HADOOP_HOME/conf/core-site.xml`

  ```xml
<property>
  <name>fs.s3.awsAccessKeyId</name>
  <value>your id</value>
</property>
<property>
  <name>fs.s3.awsSecretAccessKey</name>
  <value>your key</value>
</property>
  ```
2. Copy data to HDFS by running the following script.

  ```bash
#!/usr/bin/env bash

#Following should be obtained from core-site.xml in Hadoop conf
FSDEFAULTNAME="hdfs://<hostname>:<port>"

hadoop fs -mkdir /cacheplanner
for i in `seq 1 30`;
do
   hadoop distcp s3://robusdata/d$i $FSDEFAULTNAME/cacheplanner/d$i
done

#Optional: If you don't need TPC-H data, comment it
hadoop distcp s3://robusdata/lineitem $FSDEFAULTNAME/cacheplanner/
hadoop distcp s3://robusdata/part $FSDEFAULTNAME/cacheplanner/
  ```

3. Please change all file paths in file `/thoth/ROBUS/conf/dataset.xml` to point to your HDFS connection string.

## Configuring and running ROBUS

1. Please check the configurations in `conf` directory under `/thoth/ROBUS`. Please set `$MASTER` environment variable in `cache-env.sh` to Spark connection string. Using other configuration files, you may tune queues, data access distributions, query arrival rates, batch size, workload time, algorithm used, and so on.

2. Copy hive configuration
  ```
cp $HIVE_HOME/conf/hive-site.xml /thoth/ROBUS/conf/
  ```

3. Build ROBUS
  ```
cd /thoth/ROBUS; git pull; sbt/sbt assembly
  ```

4. `run` program takes no argument and simply sets up multi-tenant Spark cluster as per the configuration and runs the workload specified.

5. In order to repeat the experiments we carried out, please check the scripts `rundataaccess.sh`, `runarrivalrate.sh`, `runtenants.sh`, and `runbatchtime.sh`. They come with pre-configured setups and a set of workloads to evaluate the setups.

5. The results are stored in three files, paths for which are specified in `/conf/config.sh`. They are:
  + `log`: Spark log
  + `metrics`: Metrics we collect over a workload including throughput, fairness index, average cache utilization, etc.
  + `runtimes`: csv file showing each executed query and its runtime.