1. login in apps account.
2. run 'jps' to find the process id for elasticmq server

    10125 elasticmq-server-0.8.3.jar

3. kill it like `kill -9 10125`
4. start the service again.

    java -jar ~/dev/arena-vm/elasticmq-server-0.8.5.jar &

    sleep 10

    \# create local sqs queues 

    java -cp "/home/apps/app/lib/jars/*" -Darena.sqs-endpoint='http://localhost:9324' com.topcoder.arena.util.sqs.LocalSqsSetup 'http://localhost:9324' devArenaCode- compile admin-test listener-results proc-results mm-test practice srm-test

    