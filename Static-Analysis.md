# Process and tools

* Static code analysis are executed on the Crosswalk master branch on a weekly basis
* Results are uploaded to [Coverity Connect](https://cov.jf.intel.com/reports.htm#v12093/p10054) under filter "Crosswalk issues"
* Triaging and disposition of Coverity issues is done by the team (architects/leads/security champion)
* Individual bugs are created for reported violations that require fixing. High-level violations are labeled with `Release-Blocker`.
* Scripts (Python, JS) - under evaluation. Recommended tool is [Checkmark](http://goto.intel.com/checkmarx), other options [here](https://sp2010.amr.ith.intel.com/sites/sdl/Pages/Security-Tools.aspx)

# Release Criteria

* Crosswalk Beta: no criteria
* Crosswalk Stable: no high level violation present