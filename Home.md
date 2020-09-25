# How to create new Invenio/Oarepo version
* create new oarepo branch invenio-X.Y from master
* update `oarepo/version.py` to latest invenio subversion of X.Y version and add ".0.0"
* in  oarepo/invenio-integration-tests:
  * add matrix element in .travis.yml
  * add extras_require element in setup.py
  * add job into action workflow: `cat p2oarepo.section.tpl >> p2oarepo.yml`
  * replace version numbers `invenio-X.Y` in `p2oarepo.yml`

