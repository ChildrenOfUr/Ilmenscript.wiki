![walk in direction <left/right> for this many seconds <number>](http://i.imgur.com/MIOjKYd.png)

The walk block makes your character walk in the specified direction for the specified number of seconds.

If no duration is specified, your character will walk for 1 second.

***


Block Definition:
```
Blockly.Blocks['walk'] = {
    init: function() {
        this.appendDummyInput()
            .appendField("walk in direction")
            .appendField(new Blockly.FieldDropdown([["left", "left"], ["right", "right"]]), "direction");
        this.appendValueInput("length")
            .setCheck("Number")
            .appendField("for this many seconds");
        this.setPreviousStatement(true);
        this.setNextStatement(true);
        this.setColour(160);
        this.setTooltip('Moves your character in the specified direction for the specified number of seconds');
        this.setHelpUrl('https://github.com/ChildrenOfUr/Ilmenscript/wiki/walk');
    }
};
```

Code Generator:
```
Blockly.JavaScript['walk'] = function(block) {
    var dropdown_direction = block.getFieldValue('direction');
    var value_length = Blockly.JavaScript.valueToCode(block, 'length', Blockly.JavaScript.ORDER_ATOMIC);
    if (value_length == '') {
        return 'transmit("ilmenscript_walk' + dropdown_direction + '", 1);\n';
    }
    return 'transmit("ilmenscript_walk' + dropdown_direction + '", ' + value_length + ');\n';
};
```

[Block Factory](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html#ztvoko)