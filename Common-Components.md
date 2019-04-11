# Common Components

The QTI-SDK is providing base components.

## QTI BaseTypes

All QTI Base Types are available in the QTI-SDK and can be instantiated as PHP objects. The classes representing the QTI Base Types are all implementing the common `qtism\common\datatypes\QtiDatatype` interface. The existence of these classes is motivated by the fact that PHP does not natively support all the data types required by QTI (e.g. `pair`, `identifier`, ...) but must be processed by Response/Outcome/Template Processing engines that needs to know what kind of data they are manipulating at processing time.

* `identifier`: `qtism\common\datatypes\QtiIdentifier`
* `boolean`: `qtism\common\datatypes\QtiBoolean`
* `integer`: `qtism\common\datatypes\QtiInteger`
* `float`: `qtism\common\datatypes\QtiFloat`
* `string`: `qtism\common\datatypes\QtiString`
* `point`: `qtism\common\datatypes\QtiPoint`
* `pair`: `qtism\common\datatypes\QtiPair`
* `directedPair`: `qtism\common\datatypes\QtiDirectedPair`
* `duration`: `qtism\common\datatypes\QtiDuration`
* `file`: `qtism\common\datatypes\QtiFile`
* `uri`: `qtism\common\datatypes\QtiUri`
* `intOrIdentifier`: `qtism\common\datatypes\QtiIntOrIdentifier`