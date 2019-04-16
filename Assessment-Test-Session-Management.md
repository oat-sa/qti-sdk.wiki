# Assessment Test Session Management

The QTI-SDK enables to run a QTI test by providing an API enabling to track the following candidate actions:

* Begin and end attempts on item. Ending an attempt lead to item responses to be submitted, and response/outcome processing to be triggered if required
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

// Load a test composed of 3 items within a single section, in a single test part with linear navigation mode.
$testDoc = new XmlDocument();
$testDoc->load('test.xml');

/*
 * Compile the test definition into a single compact object. 
 *
 * All the information required to run a test session (outcome/response processing rules,
 * selection and ordering rules, branching and precondition rules, will be collected from 
 * the test and its related items.
 *
 * The resulting qtism\data\storage\xml\XmlCompactDocument can be persisted for later usage. 
 */
$compactDoc = XmlCompactDocument::createFromXmlAssessmentTestDocument($testDoc);

$manager = new SessionManager(new FileSystemFileManager());
$session = $manager->createAssessmentTestSession($compactDoc->getDocumentComponent());

// Begin test session.
$session->beginTestSession();

// Perform an attempt on 1st AssessmentItemSession and move to the next one.
// Candidate response is 'ChoiceA'.
$session->beginAttempt();
$session->endAttempt(new State([new ResponseVariable('RESPONSE', Cardinality::SINGLE, BaseType::IDENTIFIER, new QtiIdentifier('ChoiceA')))]);
$session->moveNext();

// Perform an attempt on 2nd AssessmentItemSession and move to the next one.
// Candidate response is 'ChoiceC'.
$session->beginAttempt();
$session->endAttempt(new State([new ResponseVariable('RESPONSE', Cardinality::SINGLE, BaseType::IDENTIFIER, new QtiIdentifier('ChoiceC')))]);
$session->moveNext();

// Perform an attempt on 3rd AssessmentItemSession and finish the AssessmentTestSession.
// Candidate response is 'ChoiceB'.
$session->beginAttempt();
$session->endAttempt(new State([new ResponseVariable('RESPONSE', Cardinality::SINGLE, BaseType::IDENTIFIER, new QtiIdentifier('ChoiceB')))]);
$session->moveNext();

// The last call to the moveNext() method causes the test session to automatically close, as there are no more items to be visited by the candidate.
```