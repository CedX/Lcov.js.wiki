Each class provided by this library has a dedicated `toString()` instance method returning the corresponding data formatted as [LCOV](http://ltp.sourceforge.net/coverage/lcov.php) string.
All you have to do is to create the adequate structure using these different classes, and to export the final result:

```js
import {FunctionCoverage, LineCoverage, LineData, Record, Report} from "@cedx/lcov";

function main() {
  const lineCoverage = new LineCoverage(2, 2, [
    new LineData(6, 2, "PF4Rz2r7RTliO9u6bZ7h6g"),
    new LineData(7, 2, "yGMB6FhEEAd8OyASe3Ni1w")
  ]);

  const record = new Record("/home/cedx/lcov.js/fixture.js", {
    functions: new FunctionCoverage(1, 1),
    lines: lineCoverage
  });

  const report = new Report("Example", [record]);
  console.log(report.toString());
}
```

The `Report.toString()` method will return a [LCOV](http://ltp.sourceforge.net/coverage/lcov.php) report formatted like this:

```
TN:Example
SF:/home/cedx/lcov.js/fixture.js
FNF:1
FNH:1
DA:6,2,PF4Rz2r7RTliO9u6bZ7h6g
DA:7,2,yGMB6FhEEAd8OyASe3Ni1w
LF:2
LH:2
end_of_record
```