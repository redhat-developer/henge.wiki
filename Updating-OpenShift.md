# Update OpenShift Origin dependency

inspirations for this document:
 - https://github.com/openshift/origin/blob/master/HACKING.md#updating-kubernetes-from-upstream
 - https://github.com/kubernetes/kubernetes/blob/master/docs/devel/development.md#godep-and-dependency-management

**You may want to work on a separate `$GOPATH`.**

## Get Henge source
```
go get -d github.com/redhat-developer/henge
```
Or checkout your fork to  `$GOPATH/src/github.com/redhat-developer/henge`:
```
mkdir -p $GOPATH/src/github.com/redhat-developer/
cd $GOPATH/src/github.com/redhat-developer/
git clone git@github.com:<yourname>/henge
cd henge
git remote add upstream https://github.com/redhat-developer/henge
git pull --ff upstream master
```

## Get Kubernetes sources
```
go get -d k8s.io/kubernetes
# You must add the Origin GitHub fork as a remote in your k8s.io/kubernetes repo
cd $GOPATH/src/k8s.io/kubernetes
git remote add openshift https://github.com/openshift/kubernetes
git fetch openshift
```


## Restore package versions for Henge to your $GOPATH
```
cd $GOPATH/src/github.com/redhat-developer/henge
godep restore
```

## Update OpenShift Origin
```
cd $GOPATH/src/github.com/openshift/origin
git checkout master
```
If you don't want to update to master you can checkout any other tag or commit.


## Restore package versions for OpenShift Origin to your $GOPATH
```
cd $GOPATH/src/github.com/openshift/origin
godep restore
```
### Errors you might get during godep restore
```
fatal: repository 'https://code.google.com/p/go-decimal-inf.exp/' not found
godep: error downloading dep (speter.net/go/exp/math/dec/inf): exit status 128
godep: Error downloading some deps. Aborting restore and check.
```
https://github.com/kubernetes/kubernetes/issues/23529 .
This has been fixed in upstream Kubernetes, but not yet in OpenShift's Kubernetes.

To fix it do this:
```
mkdir -p $GOPATH/src/speter.net/go/exp/math/dec/
cd $GOPATH/src/speter.net/go/exp/math/dec/
git clone https://github.com/go-inf/inf
```

## Save update Henge dependencies
```
cd $GOPATH/src/github.com/redhat-developer/henge
godep save
```
