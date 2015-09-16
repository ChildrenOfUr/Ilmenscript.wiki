![jump](http://i.imgur.com/Z441alD.png)

The jump block makes your player jump once. Triple-jumps still apply, so three quick consecutive jumps will trigger a triple jump.

***

Block Definition:
```
Blockly.Blocks['jump'] = {
    init: function() {
        this.appendDummyInput()
            .appendField("jump");
        this.setPreviousStatement(true);
        this.setNextStatement(true);
        this.setColour(160);
        this.setTooltip('Jumps once (triple jumps will still happen if you jump 3 times fast enough)');
        this.setHelpUrl('https://github.com/ChildrenOfUr/Ilmenscript/wiki/jump');
    }
};
```

Code Generator:
```
Blockly.JavaScript['jump'] = function(block) {
    return 'transmit("ilmenscript_jump");\n';
};
```

[Block Factory](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html#nkvapd)