Build a complete, polished ambient sound app called CITY RAIN as one self-contained HTML file. Put all HTML, CSS and JavaScript inline, with no libraries, images, fonts, audio files or network requests. Every sound must be synthesized live with the Web Audio API.

The idea: a rainy night in Lagos, heard from a bedroom window. You build your own soundscape by turning parts of the scene up and down, and the scene changes to match what you hear.

The scene:
- A pixel-art night view through a window with glass louvres: zinc rooftops, a compound with a generator, a wet road with passing headlights, a gutter dripping into a bucket, and storm clouds above.
- A limited palette: deep night blues and grays, with warm sodium-orange streetlight as the only accent.
- Each sound belongs to an object in the scene. Tap the object to switch its sound on or off, and drag up or down on it to set the volume. The object animates more as its sound gets louder.

The sound layers, all synthesized:
- Rain on a zinc roof, from light drizzle to a full downpour. The visible rain gets heavier with it.
- Thunder that rolls in at random. Lightning flashes first, and the thunder arrives after the real delay for the storm's distance, about three seconds per kilometer. A distance slider lets you bring the storm closer.
- The neighbor's generator: a low engine hum that sputters now and then.
- Distant traffic: wet tires hissing, an okada (motorbike taxi) buzzing past, the odd horn.
- A gutter dripping into a bucket. The pitch of each drip rises slowly as the bucket fills, then resets when it's emptied.
- Wind whistling through the louvres.
- Frogs and crickets that get louder as the rain eases.
- Each layer sits in its own place in the stereo field, and the whole mix sounds best on headphones.

Lagos moments (a toggle, on by default): every so often the power comes back. The streetlights flicker on, the generator coughs and goes quiet, and the other generators in the neighborhood fade out one by one. Later the power goes off again and they start back up.

Controls and features:
- Four presets: Drizzle at Dawn, Rainy Season Downpour, 3am Storm and Light Just Came Back.
- A sleep timer (15, 30, 60 or 90 minutes) that fades everything out gently.
- The current mix is saved in localStorage (wrapped in try/catch) and in the page link, so a mix can be shared.
- A start screen with one tap to begin, since browsers need a tap before audio can play.
- Respects reduced-motion settings.

Quality bar:
- The sounds should feel natural, not like obvious synthesizer noise. No clicks, pops or dropouts.
- Runs for hours without slowing down or using more memory.
- Mobile first: 60 fps on a mid-range Android phone, with no page scrolling or zooming.

Make it something a person would actually fall asleep to. Reply with only the complete HTML document, starting with <!DOCTYPE html>.
