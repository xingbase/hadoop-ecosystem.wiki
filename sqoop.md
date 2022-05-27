```sh
tar -zxvf sqoop-1.4.7.bin__hadoop-2.6.0.tar.gz -C /usr/local

mv /usr/local/sqoop-1.4.7.bin__hadoop-2.6.0/ /usr/local/sqoop


echo 'export SQOOP_HOME=/usr/local/sqoop' >> ~/.bashrc
echo 'export SQOOP_CONF_DIR=$SQOOP_HOME/conf' >> ~/.bashrc
echo 'export PATH=$PATH:$SQOOP_HOME/bin' >> ~/.bashrc
echo 'export PATH=$PATH:$SQOOP_HOME/sbin' >> ~/.bashrc

source ~/.bashrc

cp mysql-connector-java-5.1.46-bin.jar /usr/local/sqoop/lib/
cp commons-lang-2.6.jar /usr/local/sqoop/lib/

cd /usr/local/sqoop/lib/
mv commons-lang3-3.4.jar commons-lang3-3.4.jar.bak


sudo sqoop list-databases --connect "jdbc:mysql://localhost:3306?useSSL=false" --username "hive" --password "secret"

```