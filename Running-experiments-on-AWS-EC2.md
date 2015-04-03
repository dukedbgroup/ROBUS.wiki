## Launching a cluster

1. Clone the project <https://github.com/dukedbgroup/harness>.

2. Follow the instructions in the `README` at the project home to set up EC2 packages.

3. Update `${HADOOP_EC2_HOME}/local_ec2_settings.sh`. Among other configurations, make the following changes:
  `FRAMEWORK_TYPE="ROBUS"`
  `AMI_IMAGE_64="ami-ec2b0484"`

4. Launch a cluster with 1 master and N slaves using `${HADOOP_EC2_HOME}/hadoop-ec2 launch-cluster test-hadoop-cluster N`

5. Once all the nodes are joined, login to the master node by running `${HADOOP_EC2_HOME}/hadoop-ec2 login test-hadoop-cluster`

## Preparing the software

1. Run `./start_hadoop_on_slaves.sh`

2. `cp SLAVE_NAMES.txt $HADOOP_HOME/conf/slaves`

   `cp SLAVE_NAMES.txt $SPARK_HOME/conf/slaves`

3. Make sure Hadoop and Spark are running. Restart both just to be sure. Hadoop webUI should be running on port 50030 while Spark should be showing at port 8080.

4. Set up Hive warehouse directories.

  `$ $HADOOP_HOME/bin/hadoop fs -mkdir       /tmp`

  `$ $HADOOP_HOME/bin/hadoop fs -mkdir       /user/hive/warehouse`

  `$ $HADOOP_HOME/bin/hadoop fs -chmod g+w   /tmp`

  `$ $HADOOP_HOME/bin/hadoop fs -chmod g+w   /user/hive/warehouse`

## Getting the data

1. Set up your AWS credentials in Hadoop configuration `/conf/core-site.xml`

<property>
  <name>fs.s3.awsAccessKeyId</name>
  <value>your id</value>
</property>
<property>
  <name>fs.s3.awsSecretAccessKey</name>
  <value>your key</value>
</property>


## Configuring and running ROBUS
