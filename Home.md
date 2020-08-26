# How to create new Invenio/Oarepo version
* new oarepo branch invenio-X.Y from master
* in  oarepo/invenio-integration-tests:
  * add matrix section in .travis.yml
  * add job into action workflow: `cat p2oarepo.section.tpl >> p2oarepo.yml`
  * replace version numbers `invenio-X.Y` in `p2oarepo.yml`

