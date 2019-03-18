How to run the pull_request_builder:

## Local instance of obs
if you have a local instance of obs running, you can simply use the ```oscrc``` provided in the project and do:

```
docker build -t $USER/pull_request_builder .
```

then

```
docker run --network="open-build-service_default"  -v $PWD:/home/puller/pull_request_package --rm -ti $USER/pull_request_builder bash
```

and in the container, you run:

```
sudo bundle install
```

```
osc ls # it should be able to list your local obs instance projects
```

## Remote instance (i.e build.opensuse.org)

here, we have to use our own ```oscrc``` and therefore, We start the docker with a slightly different syntax:

```
 docker run -ti --rm -v "$HOME/.config/osc/oscrc:/home/puller/.config/osc/oscrc" -v "$PWD:/home/puller/pull_request_package" $USER/pull_request_builder bash
```
