https://travis-ci.org/GnarledHarpy06/Aurora/jobs/185408039

Status: Red
```
The log length has exceeded the limit of 4 MB (this usually means that the test suite is raising the same exception over and over).

The job has been terminated
```
Thus, we can't auto-fix using the patch result as the process was terminated in the middle of the build. See [coala/coala#3351] (https://github.com/coala/coala/issues/3351).
