# Assessment Test Session Management

The QTI-SDK enables to run a QTI test by providing an API enabling to track the following candidate actions:

* Item response submission
* Move back and forward across the test. Backward moves will be allowed only in case of the current QTI navigation mode is non linear
* Jump from items to items, in case of the current QTI navigation mode is non linear

## Basic Assessment Test Session Instantiation

All the interactions of the candidate with the test can be registered using `qtism\runtime\tests\AssessmentTestSession` objects. Such objects are instantiated via a `qtism\runtime\tests\SessionManager` object, taking care of dealing with all the QTI aspects to be taken into account to deliver an Assessment Test Session e.g. Item selection and ordering, Branch Rules, Preconditions, ...

```php
use qtism\runtime\tests\SessionManager;
use qtism\data\storage\xml\XmlCompactDocument;
use qtism\data\storage\xml\XmlDocument;
use qtism\common\datatypes\files\FileSystemFileManager;
use qtism\common\datatypes\QtiIdentifier;
use qtism\common\enums\BaseType;
use qtism\common\enums\Cardinality;
use qtism\runtime\common\ResponseVariable;

$testDoc = new XmlDocument();
$testDoc->load('test.xml');
$compactDoc = XmlCompactDocument::createFromXmlAssessmentTestDocument($testDoc);

$manager = new SessionManager(new FileSystemFileManager());
$session = $manager->createAssessmentTestSession($compactDoc->getDocumentComponent());

// Perform an attempt on 1st AssessmentItemSession and move to the next one.
$session->beginAttempt();
$session->endAttempt(new State([new ResponseVariable('RESPONSE', Cardinality::SINGLE, BaseType::IDENTIFIER, new QtiIdentifier('ChoiceA')))]);
$session->moveNext();

// Perform an attempt on 2nd AssessmentItemSession and move to the next one.
$session->beginAttempt();
$session->endAttempt(new State([new ResponseVariable('RESPONSE', Cardinality::SINGLE, BaseType::IDENTIFIER, new QtiIdentifier('ChoiceC')))]);
$session->moveNext();

// Perform an attempt on 3rd AssessmentItemSession and finish the AssessmentTestSession.
$session->beginAttempt();
$session->endAttempt(new State([new ResponseVariable('RESPONSE', Cardinality::SINGLE, BaseType::IDENTIFIER, new QtiIdentifier('ChoiceB')))]);
$session->moveNext();
```