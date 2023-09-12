# Checklist to create a new release

1. Update Chart.yaml version entry to the new version and edit description writing down geonode/geoserver target versions
2. Add new version to the version overview table in /README.md 
3. Update Badge in /README.md
4. check that github actions [Relase-Charts](https://github.com/zalf-rdm/geonode-k8s/actions/workflows/release.yaml) and [pages-build-deployment](https://github.com/zalf-rdm/geonode-k8s/actions/workflows/pages/pages-build-deployment) finished successfully
5. check if new version appears in helm repo with:
  * add helm repo with `helm repo add geonode-k8s https://zalf-rdm.github.io/geonode-k8s/`
  * then check for available version with `helm search repo https://zalf-rdm.github.io/geonode-k8s/ --versions` output must be something like:
```
NAME                    CHART VERSION   APP VERSION     DESCRIPTION                                       
geonode/geonode-k8s     4.1.0                           Helm Chart for Geonode a web-based application ...
geonode/geonode-k8s     1.0.0                           Helm Chart for Geonode a web-based application ...
```
6. Create github release like [1.0.0](https://github.com/zalf-rdm/geonode-k8s/releases/tag/1.0.0)
  * use auto generation but, add PRs with your own words inside the changelog, not the issue description
