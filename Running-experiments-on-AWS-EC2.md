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

2. 

## Getting the data

## Configuring and running ROBUS
