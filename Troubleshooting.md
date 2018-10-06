## Deployment in pipeline successful but website does not update

- SSH into VM instance
- `docker container ls`
- To SSH into container, `docker exec -it <container-name> sh`
- To see container logs, `docker events&` then `docker logs <container-id>` (see also https://serverfault.com/questions/596994/how-can-i-debug-a-docker-container-initialization)
- Check firewalls in GCP console
- Check CI pipeline logs
- Kill VM instance and re-deploy (sometimes the VM instance does not update correctly and the new container cannot replace the old one; might be because of `beta` in `gcloud beta update-instance`)