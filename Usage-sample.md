Here is a minimal sample that works in jsfiddle and similar tools/
It uses polymer paper-input, paper-button and paper-drop-down-menu elements.
<https://jsfiddle.net/paganaye/h932rkr8/5/>

    <script src="https://rawgit.com/thomellis/polymer-cdn/master/lib/webcomponentsjs/webcomponents-lite.min.js"></script>
    <link rel="import" href="https://rawgit.com/thomellis/polymer-cdn/master/lib/polymer/polymer.html">
    <link rel="import" href="https://rawgit.com/thomellis/polymer-cdn/master/lib/paper-button/paper-button.html">
    <link rel="import" href="https://rawgit.com/thomellis/polymer-cdn/master/lib/paper-dropdown-menu/paper-dropdown-menu.html">
    <link rel="import" href="https://rawgit.com/thomellis/polymer-cdn/master/lib/paper-input/paper-input.html">
    <link rel="import" href="https://rawgit.com/thomellis/polymer-cdn/master/lib/paper-item/paper-item.html">
    <link rel="import" href="https://rawgit.com/thomellis/polymer-cdn/master/lib/paper-menu/paper-menu.html">
    <paper-input label="Your name" value="Pascal GANAYE"></paper-input>
    <paper-dropdown-menu label="Your favourite pastry">
        <paper-menu class="dropdown-content" selected="1">
            <paper-item>Croissant</paper-item>
            <paper-item>Donut</paper-item>
            <paper-item>Financier</paper-item>
            <paper-item>Madeleine</paper-item>
        </paper-menu>
    </paper-dropdown-menu>
    <paper-button raised>Submit</paper-button>
