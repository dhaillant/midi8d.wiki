Welcome to the midi8d wiki!

MIDI8d is a 8 Gate outputs module, with 1 MIDI input.
It can be programmed with different Arduino skectches, and be transformed into either a 8 addressable MIDI Drum outputs, or a MIDI clock output.

# midi_8_drum_gates.ino
The midi_8_drum_gates.ino sketch reacts to incoming MIDI messages on channel 10 (usually dedicated to drums) and activates 8 independent drum modules.
By default, each Gate Output is activated by NoteOn and NOteOff MIDI messages, from Key #36 (C1) up to key #43 (G1).

The MIDI channel and the starting Key number can be set into code.

<table>
<tr><td>Gate 1</td><td>C1</td><td>#36</td></tr>
<tr><td>Gate 2</td><td>C#1</td><td>#37</td></tr>
<tr><td>Gate 3</td><td>D1</td><td>#38</td></tr>
<tr><td>Gate 4</td><td>D#1</td><td>#39</td></tr>
<tr><td>Gate 5</td><td>E1</td><td>#40</td></tr>
<tr><td>Gate 6</td><td>F1</td><td>#41</td></tr>
<tr><td>Gate 7</td><td>F#1</td><td>#42</td></tr>
<tr><td>Gate 8</td><td>G1</td><td>#43</td></tr>
</table>

See:
* https://www.midi.org/specifications-old/item/gm-level-1-sound-set
* https://musescore.org/sites/musescore.org/files/General%20MIDI%20Standard%20Percussion%20Set%20Key%20Map.pdf)