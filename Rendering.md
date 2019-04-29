The QTI-SDK is delivered with a rendering engine aiming at compiling assessment contents in a suitable shape for the client-side. The way the rendering engine operates is very simple. It is given a QtiComponent object that will be rendered as HTML markup. It will be traversed recursively and every nested QtiComponent object will be rendered in its most appropriated HTML element equivalent, with the class attribute value set as `qti-[qtiClassName]` where `qtiClassName` is the related QTI class of the QtiComponent object, prefixed with `qti-`. Every QTI component is then given some semantics that the client-side can deal with to understand the provided content.

```php
use qtism\runtime\rendering\markup\goldilocks\GoldilocksRenderingEngine;
use qtism\data\storage\xml\XmlDocument;

$renderer = new GoldilocksRenderingEngine();
$itemDoc = new XmlDocument('2.1');
$itemDoc->load('choice_multiple.xml');

$rendered = $renderer->render($itemDoc->getDocumentComponent());
echo $rendered->saveXML();
```

The example above will output the following markup.

```html
<div data-identifier="choiceMultiple" data-title="Composition of Water" data-adaptive="false" data-time-dependent="false" class="qti-assessmentItem">
  <div class="qti-itemBody">
    <div data-response-identifier="RESPONSE" data-shuffle="true" data-max-choices="0" data-min-choices="0" data-orientation="vertical" class="qti-choiceInteraction qti-vertical qti-count-6">
      <p class="qti-prompt">Which of the following elements are used to form water?</p>
      <ul>
        <li data-identifier="H" data-fixed="false" class="qti-simpleChoice">Hydrogen</li>
        <li data-identifier="He" data-fixed="false" class="qti-simpleChoice">Helium</li>
        <li data-identifier="C" data-fixed="false" class="qti-simpleChoice">Carbon</li>
        <li data-identifier="O" data-fixed="false" class="qti-simpleChoice">Oxygen</li>
        <li data-identifier="N" data-fixed="false" class="qti-simpleChoice">Nitrogen</li>
        <li data-identifier="Cl" data-fixed="false" class="qti-simpleChoice">Chlorine</li>
      </ul>
    </div>
  </div>
</div>
```