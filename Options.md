Options are an easy and powerful way for you to customize your proxies. Options can be applied to entire batches of cards or even individual cards!

## How to
To use options for an entire batch of cards, append them to the command you are executing, e.g.
```
java -jar proximity.jar --cards=YOUR_DECK_LIST --use_official_art=true --reminder_text=true --template=normal.zip
```

To apply an option to an individual card, append it to the end of the card line:
```
1x Arcane Signet (afc) --use_official_art=false
1x Cosima, God of the Voyage // The Omenkeel
1x Elbrus, the Binding Blade // Withengar Unbound
1x Avacyn, Angel of Hope (2xm) --use_official_art=false --border=false --artist_outline=true --override=artist:SomeCustomArtist
1x Avenger of Zendikar (cmr)
1x Douse in Gloom (MB1)
1x Douse in Gloom (GPT)
1x Takklemaggot
```

## Built-in Options
| Name | Type | Default | Description |
| ---  | --- | --- | --- |
| `debug` | `boolean` | `false` | If enabled, boxes will be drawn around text bounds and there will be some very verbose log output<br>*Note: Can only be applied to the entire batch* |
| `threads` | `int` | 10 | The number of threads to use when rendering cards<br>*Note: Can only be applied to the entire batch* |


## Template Options
Templates are also able to define options with their own default values. You can see a list of options provided by your template by adding the `--help` flag to your command:
```
java -jar proximity.jar --template=M15-Master-Template.zip --help
```