Once you get your VM, all the services are up by default using the latest code. If you meet any problem or change some thing you can easily build, deploy and start the services.

1. Login VM as `apps` account.
2. Stop all services:  `killall java` (run `jps` to make sure all the java processes are stopped).
3. Apply your changes if any.
4. Rebuild and Deploy the new pieces (`cd ~/dev/arena-vm`, `sh deploy_arena.sh`)
5. Restart the services: `sh start-services_arena.sh`