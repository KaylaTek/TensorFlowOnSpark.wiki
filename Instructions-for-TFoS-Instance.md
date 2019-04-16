# AWS-HADOOP Spark Cluster Setup
Steps 1-13 have already been done in the AWS-SNAPSHOT: TFoS_Setup.

This guide is written assuming you are using a [CENTOS AWS Image](https://aws.amazon.com/marketplace/pp/B00O7WM7QW?qid=1555441215491&sr=0-1&ref_=srh_res_product_title)

AWS security group: create a security group with two rules
* Allow all traffic from your IP
* Allow all traffic from members of the security group

1. Update Environment

`sudo yum update -y`

2. change the default umask to 022 to avoid permission issues

`echo "umask 022" >> ~/.bashrc`

3. Add packages required for installation

`sudo yum install git zip bzip -y`

4. Install Java

	`sudo yum install java-1.8.0-openjdk-devel -y`

5. Grab Hadoop 
```
	wget https://www-us.apache.org/dist/hadoop/common/hadoop-3.1.2/hadoop-3.1.2.tar.gz`
	tar -xvf hadoop-3.1.2.tar.gz
```
6) Grab Spark
```
        wget https://www-us.apache.org/dist/spark/spark-2.4.1/spark-2.4.1-bin-hadoop2.7.tgz
	tar -xvf spark-2.4.1-bin-hadoop2.7.tgz
```
7) Grab Anaconda
```
	wget https://repo.anaconda.com/archive/Anaconda3-2019.03-Linux-x86_64.sh 
	sh Anaconda3-2019.03-Linux-x86_64.sh 
	change default install location to /usr/opt/anaconda3
	conda update conda -y
```
8) Install Maven
```
	wget https://www-us.apache.org/dist/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.tar.gz
	tar xvf apache-maven-3.6.0
```
9) Edit Environment Variables in /etc/profile.d/env_setup.sh or ~/.bashrc
```
	export JAVA_HOME=/path/to/java (ex: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.201.b09-2.el7_6.x86_64/)
	export SPARK_HOME=/path/to/spark
	export HADOOP_HOME=/path/to/hadoop
        export PYSPARK_PYTHON=/usr/opt/anaconda3/bin/python
	export PYSPARK_DRIVER_PYTHON=jupyter
	export PYSPARK_DRIVER_PYTHON_OPTS='notebook'
	export MAVEN_HOME=/path/to/maven
	export PATH=$PATH:$SPARK_HOME/bin:$HADOOP_HOME/bin:$MAVEN_HOME/bin
	export HADOOP_CONF_DIR=/path/to/hadoop/etc/hadoop
	export HDFS_LIB=/usr/opt/hadoop-3.1.2/lib/native/
	export LIB_JVM=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.201.b09-2.el7_6.x86_64/jre/lib/amd64/server/
```
        source env file or logout and login

10) Install Tensorflow and TensorflowOnSpark
```
    conda install -c anaconda tensorflow 
    pip install tensorflowonspark
```
Note: I have run into gcc and glib issues when using the pip install of tensorflow in this configuration, but they do not seem to occur when using the conda install

12) Add Repositories
```
	mkdir ~/github
	cd ~/github
	git clone https://github.com/yahoo/TensorFlowOnSpark.git 	
	git clone https://github.com/tensorflow/ecosystem.git
        git clone https://github.com/tensorflow/tensorflow.git
        git clone https://github.com/tensorflow/models.git
        git clone https://github.com/tensorflow/datasets.git
```
* Add TF0S_Home to profile.d/env_setup.sh or ~/.bashrc

`export TFoS_HOME=~/github/TensorFlowOnSpark`

13) Build Jars for TensorflowOnSpark (Optional)
* Create tensorflow-hadoop jar
```
	cd ecosystem/hadoop
	mvn clean package
        mvn install
```
* Create spark-tensorflow-connector
```
	cd ecosystem/spark/spark-tensorflow-connector
        mvn clean install
```

13) Install Docker
```
	sudo yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine
	sudo yum install -y yum-utils \
  		device-mapper-persistent-data \
  		lvm2
  	sudo yum-config-manager \
    	--add-repo \
    	https://download.docker.com/linux/centos/docker-ce.repo
        sudo yum install docker-ce docker-ce-cli containerd.io
```

14) Add SSH Key to env
```
	scp -i your_ssh_key.pem /local/file user@address:/remote/location (ex: centos@ec2-111-11-11-111.compute-1amazonaws.com:~/.ssh)
```
## Setting Up Hadoop

In depth Hadoop Instructions available here: 
	https://medium.com/@jeevananandanne/setup-4-node-hadoop-cluster-on-aws-ec2-instances-1c1eeb4453bd

15) Create SSH Config File

```
	vi ~/.ssh/config
		Host namenode
		  HostName private_dns_name
		  User centos
		  IdentityFile ~/.ssh/MyLab_Machine.pem
		Host datanode1
		  HostName private_dns_name
		  User centos
		  IdentityFile ~/.ssh/MyLab_Machine.pem
		Host datanode1
		  HostName private_dns_name
		  User ubuntu
		  IdentityFile ~/.ssh/MyLab_Machine.pem
		Host datanode3
		  HostName private_dns_name
		  User centos
		  IdentityFile ~/.ssh/MyLab_Machine.pem

	scp ~/.ssh/config namenode:~/.ssh
```

16) Configure Passwordless login

```
	ssh namenode
	ssh-keygen -f ~/.ssh/id_rsa -t rsa -P ""
	cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
	ssh datanode1 'cat >> ~/.ssh/authorized_keys' < ~/.ssh/id_rsa.pub
	ssh datanode2 'cat >> ~/.ssh/authorized_keys' < ~/.ssh/id_rsa.pub
	ssh datanode3 'cat >> ~/.ssh/authorized_keys' < ~/.ssh/id_rsa.pub
```

17) Configure Hadoop (all nodes)

	`cd $HADOOP_CONF_DIR`

	* Add this code to core-site.xml

    ```
		<configuration>
	  		<property>
	    		<name>fs.defaultFS</name>
	    		<value>hdfs://<your namenode public dns name>:9000</value>
	  		</property>
		</configuration>
    ```


    * Add this code to yarn-site.xml

    ```
		<configuration>

		<!— Site specific YARN configuration properties -->

			<property>
		    	<name>yarn.nodemanager.aux-services</name>
		    	<value>mapreduce_shuffle</value>
		  	</property>
		  	<property>
		    	<name>yarn.resourcemanager.hostname</name>
		    	<value><your namenode public dns name></value>
		  	</property>
		</configuration>
    ```

    * Add this code to mapred-site.xml

    ```
		<configuration>
	  		<property>
	    		<name>mapreduce.jobtracker.address</name>
	    		<value><your namenode public dns name>:54311</value>
	  		</property>
	  		<property>
	    		<name>mapreduce.framework.name</name>
	    		<value>yarn</value>
	  		</property>
		</configuration>
    ```
18) Configure NameNode

	* Add this to /etc/hosts

    ```
		<namenode_Private_IP> namenode_Private_DNS
		<datanode1_Private_IP> datanode1_Private_DNS
		<datanode2_Private_IP> datanode2_Private_DNS
		<datanode3_Private_IP> datanode3_Private_DNS
		127.0.0.1 localhost
    ```
	* Edit the $HADOOP_CONF_DIR/workers file 
    ```
		datanode1_Private_DNS
		datanode2_Private_DNS
		datanode3_Private_DNS
    ```
	* Edit $HADOOP_CONF_DIR/masters
    ```
		namenode_Private_DNS
    ```

    * Add this code to hdfs-site.xml

    ```
		<configuration>
		  	<property>
		    	<name>dfs.replication</name>
		    	<value>3</value>
		  	</property>
		  	<property>
		   		<name>dfs.namenode.name.dir</name>
		    	<value>file:///<$HADOOP_HOME>/data/hdfs/namenode</value>
		  	</property>
		</configuration>
    ```
19) Configure DataNodes
    * add this to $HADOOP_CONF_DIR/hdfs-site.xml
    ```	
	<configuration>
	  	<property>
	    	<name>dfs.replication</name>
	    	<value>3</value>
	  	</property>
	  	<property>
	    	<name>dfs.datanode.data.dir</name>
	    	<value>file:///<$HADOOP_HOME>/data/hdfs/datanode</value>
	  	</property>
	</configuration>
    ```
20) On All Nodes:
    ```
	sudo mkdir -p $HADOOP_HOME/data/hdfs/datanode
	sudo chown -R centos $HADOOP_HOME
    ```
21) Start Hadoop Cluster

	* Start HDFS
    ```
		hdfs namenode -format
		$HADOOP_HOME/sbin/start-dfs.sh
    ```
	* Start YARN
    ```
		$HADOOP_HOME/sbin/start-yarn.sh
    ```

       * Create directory in hdfs

    ```
	hdfs dfs -mkdir -p /user/centos
    ```

## Tensorflow on Spark Instructions

22) Get MNIST Data
    ```
	mkdir ${HOME}/mnist
	pushd ${HOME}/mnist >/dev/null
	curl -O "http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz"
	curl -O "http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz"
	curl -O "http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz"
	curl -O "http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz"
	zip -r mnist.zip *
	popd >/dev/null
	hdfs dfs -put $HOME/mnist /user/centos/mnist/
    ```

23) Add .jars to HDFS
    ```
	hdfs dfs -put /local/file/location/ /user/centos/<tensorflow-hadoop.jar>
	hdfs dfs -put /local/file/location/ /user/centos/<spark-tensorflow-connector.jar>
    ```

24) update environment variables
    ```
	export LD_LIBRARY_PATH=$LIB_HDFS:$LIB_JVM:${PATH}
	export QUEUE=default
    ```

25) save images and labels as CSV files
    ```
	${SPARK_HOME}/bin/spark-submit \
	--master yarn \
	--deploy-mode cluster \
	--queue ${QUEUE} \
	--num-executors 2 \
	--executor-memory 3G \
	--archives hdfs:///user/${USER}/mnist/mnist.zip#mnist \
	$TFoS_HOME/examples/mnist/mnist_data_setup.py \
	--output mnist/csv \
	--format csv
    ```

    * May need to update mnist_spark.py with solution from following issue page 
	https://github.com/yahoo/TensorFlowOnSpark/issues/100

        * Replace this line 
        ```
	    dataRDD = images.zip(labels) 
        ```

        * With these lines

        ```
	    labels_zipped = labels.zipWithIndex()
	    images_zipped = images.zipWithIndex()
	    dataRDD = images_zipped.map(lambda x: (x[1], x[0])).join(labels_zipped.map(lambda x: (x[1], x[0]))).map(lambda x: (x[1][0], x[1][1]))
        ```

26) Run Distributed Training
    ```
	spark-submit \
	--master yarn \
	--deploy-mode cluster \
	--queue ${QUEUE} \
	--num-executors 2 \
	--executor-cores 1 \
	--executor-memory 2g \
	--conf spark.dynamicAllocation.enabled=false \
	--conf spark.executorEnv.LD_LIBRARY_PATH=$LD_LIBRARY_PATH \
	--conf spark.executorEnv.CLASSPATH="$($HADOOP_HOME/bin/hadoop classpath --glob)" \
	--py-files $TFoS_HOME/examples/mnist/spark/mnist_dist.py \
	--conf spark.yarn.maxAppAttempts=1 \
	--conf spark.yarn.executor.memoryOverhead=4096 \
	$TFoS_HOME/examples/mnist/spark/mnist_spark.py \
	--images mnist/csv/train/images \
	--labels mnist/csv/train/labels \
	--mode train \
	--model mnist_model
    ```

27) Run Distributed Inference
    ```
	spark-submit \
	--master yarn \
	--deploy-mode cluster \
	--queue ${QUEUE} \
	--num-executors 2 \
	--executor-cores 1 \
	--executor-memory 2g \
	--conf spark.dynamicAllocation.enabled=false \
	--conf spark.executorEnv.LD_LIBRARY_PATH=$LD_LIBRARY_PATH \
	--conf spark.executorEnv.CLASSPATH="$($HADOOP_HOME/bin/hadoop classpath --glob)" \
	--py-files $TFoS_HOME/examples/mnist/spark/mnist_dist.py \
	--conf spark.yarn.maxAppAttempts=1 \
	--conf spark.yarn.executor.memoryOverhead=4096 \
	$TFoS_HOME/examples/mnist/spark/mnist_spark.py \
	--images mnist/csv/test/images \
	--labels mnist/csv/test/labels \
	--mode inference \
	--model mnist_model \
	--output predictions
    ```