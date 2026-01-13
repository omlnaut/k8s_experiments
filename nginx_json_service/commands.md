internal s3-mock test
kubectl run curl-test --image=curlimages/curl -i --tty --rm --restart=Never -- http://mock-s3-service/users.json