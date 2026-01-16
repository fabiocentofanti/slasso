## Test environments
* local R installation, R 4.0.5
* GitHub Actions (ubuntu):   devel, release, oldrel-1
* GitHub Actions (windows): release
* Github Actions (macOS): release

## R CMD check results
0 errors | 0 warnings | 0 notes

## Comments
This submission is a patch update correcting a CRAN NOTE related to the explicit specification of the C++ standard (CXX11).
The C++ standard specification has been removed, allowing the default C++17 standard to be used, as recommended by CRAN.