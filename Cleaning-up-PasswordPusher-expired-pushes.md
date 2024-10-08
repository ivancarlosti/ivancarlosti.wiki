PasswordPusher do not clean up automatically their pushes after expiration.

To solve it, run periodically (as root or add `sudo` before `docker` commands):

1. Find the container ID running `docker ps`
2. Run `docker exec -it <ContainerID> sh` to enter container's shell
3. Run on container `rake daily_expiration` to delete expired pushes
4. Run on container `rake delete_expired_and_anonymous` to delete logs for expired anonymous pushes