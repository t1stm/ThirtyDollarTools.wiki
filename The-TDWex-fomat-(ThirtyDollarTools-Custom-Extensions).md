# Explained
This wiki page explains all custom events only present in the [_**Thirty Dollar Tools**_](https://github.com/t1stm/ThirtyDollarTools) projects.

## Format
The formatting of the events is a bit different to not fully break compatibility with the Thirty Dollar Website. Events that allow setting values use parentheses `()` and start with `#` instead of `!`. This is so that the Thirty Dollar Website doesn't recognize them as sounds and try to parse them, which will result in an error.

Currently the only way to use these custom events is to edit the TDW sequence files directly, but in the near future, the [Thirty Dollar Visualizer](https://github.com/t1stm/ThirtyDollarTools/blob/master/ThirtyDollarVisualizer/README.md) will support editing sequences and will also include support for the TDWex events.

# All TDWex events

## Comments
This isn't really an event, but given how the Thirty Dollar Website parses sequences, it's counted as an event. The comment disappears entirely when the sequence calculation stage is reached. You make a comment using a hash with a space after it `# |`. Here's an example.

```ruby
# Epic comment here. Feast your eyes upon thee commenteer.
They also support multiple lines until a pipe has been reached |
# On no! A pipe symbol |
# Currently you cannot use a pipe symbol in a comment itself |

!speed@128|!speed@2@x|
boom@1|_pause=3|!divider|
```

## The Define Event
Allows you to create a [shorthand](https://en.wikipedia.org/wiki/Shorthand) for a combination of sounds and events.

### Defining
To define an event you have two custom events you have to use. You start a define window with `|#define(name)|` and replace `name` with an actual name you want to use. One thing to keep in mind is that using a name that is already used by a sound will result in the sound being used.
Once you have added all events that the shorthand will put, you end the define window with the event `|#enddefine|`

Here's a full example of a define.

```
#define(cool_sound)|
mariopaint_flower|!combine|mariopaint_car%70|!combine|mariopaint_plane@-12%30| 
# keep in mind that you have to close the events that you are defining so that the parser can see the #enddefine event |
# this applies to comments as well |
#enddefine|
```

### Usage
After a shorthand is defined you can use it in the sequence directly just like you would a normal sound. You can even pitch it up / down and it will pitch all sound in the define. Their volume is also affected with the `%` modifier.

Example: 
```ruby
# the define is above this line.
!speed@128|!speed@2@x|!divider|

cool_sound|cool_sound@-2|!combine|cool_sound@4%50| # and continuing ...
```