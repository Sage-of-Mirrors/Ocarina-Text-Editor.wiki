This page documents the control tags and other control characters used by the editor to represent *Ocarina of Time*'s text control codes.

## Table of Contents
* [\<Color:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#colorx)
* [\<Delay:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#delayx)
* [\<Draw Char\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#draw-char)
* [\<Draw Instant\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#draw-instant)
* [\<Fade:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#fadex)
* [\<High Score:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#high-scorex)
* [\<Icon:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#iconx)
* [\<Jump:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#jumpx)
* [\<No Skip\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#no-skip)
* [\<Pixels Right:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#pixels-rightx)
* [\<Player\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#player)
* [\<Sound:x\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#soundx)
* [\<Two Choices\> and \<Three Choices\>](https://github.com/Sage-of-Mirrors/Ocarina-Text-Editor/wiki/Control-Tags#two-choices-and-three-choices)

## \<Color:x\>

The \<Color:x\> tag changes the color of the text that follows it, with x being the color to change to. There are 8 pre-defined colors available:

* White
* Red
* Green
* Blue
* Light Blue
* Pink
* Yellow
* Black

For example, \<Color:Red\> will change the color of the text following it to red.

## \<Delay:x\>

\<Delay:x\> will cause the text to stop drawing for x amount of frames. This is used to create pauses in dialog.

## \<Draw Char\>

\<Draw Char\> will set the character draw type to character-by-character. That is, text drawn after this tag will be "typed" out. For example, "Link" would be rendered as "L-i-n-k" with a short delay between characters, instead of appearing instantly like "Link".

## \<Draw Instant\>

\<Draw Instant\> will set the character draw type to instant. That is, text drawn after this tag will be rendered instantly. For example, "Link" would be rendered as "Link" rather than being typed out, like "L-i-n-k".

## \<Fade:x\>

The \<Fade:x\> tag will cause the game to wait for x amount of frames before automatically closing the textbox, without player input.

## \<High Score:x\>
\<High Score:x\> will display the high scores for certain minigames, with x being the minigame to display a high score for. Currently, x is displayed as the minigame's ID, but a key can be found [here](http://wiki.cloudmodding.com/oot/Text_Format#Highscore_Values).

## \<Icon:x\>

The \<Icon:x\> tag inserts an icon into the textbox at the tag's position, with x being the item to display. Currently, the icon to display is shown as the icon's ID in the editor.

## \<Jump:x\>

\<Jump:x\> will cause the game to load another message after the current one, with x being the ID of the message to load.

## \<No Skip\>

The \<No Skip\> tag, used *only* at the start of a message, prevents the player from causing the text to be displayed instantly. That is, the player cannot continue until the entire message has been displayed.

## \<Pixels Right:x\>

\<Pixels Right:x\> will shift the text that follows it x pixels to the right. This is used to center text within a textbox.

## \<Player\>

The \<Player\> tag will print the name of the current file in the textbox, effectively printing the player's name.

## \<Sound:x\>

\<Sound:x\> will play a sound, determined by the value of x. Currently, the sound ID is displayed as a number, but a list of valid IDs can be found [here](http://wiki.cloudmodding.com/oot/Text_Format#Sound_Values).

## \<Two Choices\> and \<Three Choices\>

These tags are used to allow the player to choose either two or three options, such as whether they want to play a minigame. These tags are only used to show the choice superficially; the results of the choice are handled by the speaker that created the textbox.