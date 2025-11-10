The following are some of the recent fields we discussed for collection along with some attempts to clarify their meanings as well as how they might get populated.

* name of package
  * look in project.janet / info.jdn
* author
  * project.janet / info.jdn
  * misc
    * username, not full name?
    * include forge
* repo link
  * if multiple, try to determine canonical
* repository type
  * git
  * hg
  * fossil
* keywords / tags / whatever
  * look at framacalc effort?
  * take topic info in github's case?
* blurb
  * look in project.janet or info.jdn first
  * repository description
    * codeberg - description field (below Code and above x commits)
    * git.envs.net - unknown
    * git.sr.ht - description field (below ~user/... and above latest commit)
    * github.com - below "About" (top right of repo page)
    * gitlab.com - below "Project information" (top leftish of repo page)
    * notabug.org - below "Files" (top leftish of repo )
* license
  * project.janet / info.jdn
  * look in repository
* version (commit, commit date)
  (because we need to be clear about what the collected info
   refers to)
* documentation links

