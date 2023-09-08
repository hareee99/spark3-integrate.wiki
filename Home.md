Welcome to the spark3-integrate wiki!

./dev/make-distribution.sh -name=2.6.0-cdh5.13.3 -pip --tgz -Phive-1.2 -Phive-thriftserver -Dhive.version=1.2.1 -Pyarn -Pkubernetes -Phadoop-2.7 -Dhadoop.version=2.6.0-cdh5.13.3 -Dscala.version=1.12.15 -Dmaven.test.skip=true