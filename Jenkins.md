## Jenkins

There is a Jenkins instance running on <https://jenkins.perkin.org.uk/>
configured to automatically build pushes to both the
[cross-extra](https://github.com/twistmyarm/cross-extra) and
[illumos-gate](https://github.com/twistmyarm/illumos-gate) repositories.

Each build is driven by a `Jenkinsfile` located at the root of each repository.
One of the reasons for doing it this way is so that all of the details required
to perform builds are fully public, rather than residing in private Jenkins
configuration.

It also ensures, at least to a certain extent, that builds do not rely on build
artefacts on the host.  Each Jenkins stage is configured to only use either
basic host tools (that should be fully documented), or output from a previous
Jenkins stage.

It should be possible for anybody to replicate the Jenkins scripts locally on
their build hosts to produce similar output.  If not it's definitely a bug!
