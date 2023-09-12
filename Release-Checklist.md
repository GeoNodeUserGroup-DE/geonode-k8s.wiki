## Checklist to create a new release

**Create a final release branch like: `release-$version` with a PR for a new release. The final PR should contain:**
1. Update Chart.yaml version entry to the new version and edit description writing down geonode/geoserver target versions
2. Add new version to the version overview table in /README.md 
3. Update Badge in /README.md
4. Go through all docs/ files and check if they are still up to date, with the changes comming to this release, if not **UPDATE DOCS**
5. update /charts/geonode/README.md (this happens automatically by the pre-commit)
6. **DO NOT DELETE FINAL RELEASE BRANCHES**

**After merge this commit:**
1. check that github actions [Relase-Charts](https://github.com/zalf-rdm/geonode-k8s/actions/workflows/release.yaml) and [pages-build-deployment](https://github.com/zalf-rdm/geonode-k8s/actions/workflows/pages/pages-build-deployment) finished successfully

**When everything looks good so far:**
1. Create github release like [1.0.0](https://github.com/zalf-rdm/geonode-k8s/releases/tag/1.0.0)
  * use auto generation but, add PRs with your own words inside the changelog, not the issue description
  * check latest release
2. check if new version appears in helm repo with:
  * add helm repo with `helm repo add geonode-k8s https://zalf-rdm.github.io/geonode-k8s/`
  * if you already have added the repo before run a `helm repo update` to update repo
  * then check for available version with `helm search repo https://zalf-rdm.github.io/geonode-k8s/ --versions` output must be something like:
```
NAME                    CHART VERSION   APP VERSION     DESCRIPTION                                       
geonode/geonode-k8s     4.1.0                           Helm Chart for Geonode a web-based application ...
geonode/geonode-k8s     1.0.0                           Helm Chart for Geonode a web-based application ...
```
3. check that the new version appears on [artifacthub](https://artifacthub.io/packages/helm/geonode-k8s/geonode-k8s) 