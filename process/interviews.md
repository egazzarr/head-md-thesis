# Interviews

## Gordan Savičić

*Co-author of the [Critical Engineering Manifesto](https://criticalengineering.org/).*

**AIS is used for security and emergencies, but also for surveillance. It's an interesting technology for thinking about the desire to be seen, or to hide. When did you start experimenting with it?**

Nowadays there are more high-tech tools like GPS and Starlink, but AIS is still a powerful form of radio communication that works point to point. Once, we managed to hack an AIS transmitter and pretended to be Jeff Bezos's yacht. It was only in the local area though. It didn't show up on MarineTraffic. I thought I would have been in trouble otherwise.

**Occupying the radio spectrum requires an amateur radio licence, which technically lets you transmit a message anywhere in the world. You have one. What made you get it? I've been looking into old QSL cards, and they're very beautiful objects…**

Even though I've been working on this for a long time, there's still some magic in seeing what an antenna does. I wanted to be able to legally transmit information through these objects. And yes, QSL cards are very beautiful things. I got really passionate about them because I love hiking, and there were people transmitting their call signs only from mountain peaks. Quite cool!

Passing the amateur radio exam to get a call sign was almost a performative act, really. I went to the official building in Bienne, Switzerland, to take the exam alongside lots of older people. It was all still pen and paper; only a calculator was allowed. It was quite funny and old-fashioned. I passed, but to be honest I've never transmitted my call sign on the radio.

My friends make fun of me, saying that if all communication networks went down, I'd be their point of contact with the rest of the world. But I think if all communication networks were down, there would be a much bigger problem than transmitting call signs to other people.

**Did you choose your call sign, HB3XAX?**

No, it's assigned through an official Swiss protocol.

**A beautiful property of radio communication is that, being analogue, it can only be intercepted at the moment of transmission, if somebody happens to be listening. This is why decentralisation, and sometimes acts of resistance, are tied to this medium: it's hard to trace. I'm looking into how people use radio signals for these purposes. Do you have any examples?**

Well, amateur transmissions are sometimes encoded, but not encrypted. That's why they're amateur.

The mesh network community is much more serious about encryption. The [Reticulum](https://reticulum.network/) crypto mesh network, for example, can run over any carrier (TCP/IP, FM radio…) and encrypts the information. The person who invented it runs it as a one-man show, which is either destined to pick up and grow a community around it, or disappear forever. I think they may also have sold the software to NATO, so that might be worth looking into.

Another concept you might be interested in is the **sneakernet**: sharing information over smaller, human networks (I hand you a hard disk, for instance). These rely on personal protocols and small devices, and they're a way of injecting parasitic information into a larger network.

**You're organising a project called *Islands of Conviviality*, on a sailing boat around the Croatian islands. What does it involve?**

The core of the project is to build a solar-powered web server: one solar panel and one battery. That way, the website is up when the sun is up and goes down at night. The idea is to investigate not being online and connected 24/7, but only when resources are available. We'll also run talks and discussions on the topic, and build more tools while on board.

It's hard to run a project on a sailing boat, though. The conditions are tough: everything is moving all the time, the battery runs down, and people also have to manoeuvre the boat and handle the sails.

**In 2022 you explored the "antenna zoo" in *Antenna Fieldguide* with Selena Savić at the Museum für Kommunikation in Berlin, and you've done a lot of work across the city to make radio infrastructure more perceptible. What are your best findings about antennas? How do you build a good one?**

Building an antenna depends on what you want to listen to, but generally, the longer it is, the lower the frequency it picks up. Its shape determines its directionality: a single spike is a monopole; a cross-shaped or two-armed antenna, like those used for AIS, is a dipole.

**Have you ever transmitted signals over a very long distance?**

Yes. Once we built an antenna out of a very long wire (a pain to set up), using 20 W of power, and we could send a signal around 300 km away.

Even more interesting, I'd say, is **QRP**, the practice of sending signals as far as possible with as little power as possible. I think that's a good paradigm for long-range communication, which uses the Earth's ionosphere to extend the signal.

**How do you envision the electromagnetic spectrum?**

There are a number of works investigating this, and I tend to see it from different perspectives. One is the very technical one: frequency allocation tables, with different visualisations for different frequencies. I've also built field guides myself, falling into the trap of categorisation.

In my work, though, I try to visualise the spectrum through its infrastructures: the concrete elements that make it up, like antennas. Visualising something can mean making the infrastructure more understandable, or making its vulnerabilities more visible, as with the Jeff Bezos AIS hack. Critical work needs critical actions.

You might be interested in the **RTL-SDR**, a dongle you plug into your computer. Through software, it basically does what a crystal radio did in the past. Depending on the antenna you build, you can listen to all kinds of signals. The software itself is a bit of a black box, though.

### References

- **Mapping the EM spectrum:** [Frequensea](https://enigmeta.com/projects/2015-frequensea/) and [Visualizing the electromagnetic spectrum with Frequensea and an RTL-SDR](https://www.rtl-sdr.com/visualizing-the-electromagnetic-spectrum-with-frequensea-and-an-rtl-sdr/)
- **Reticulum:** [reticulum.network](https://reticulum.network/), and [Reticulum over shortwave radio](https://github.com/RFnexus/reticulum-over-hf)
- **A newsletter of obscure radio things:** [Experimental Radio News](https://www.experimentalradio.news/)
- **An old-school atlas of the EM spectrum:** [Atlas de l'espace électromagnétique (Libération)](https://www.liberation.fr/ecrans/2008/03/20/zoom-atlas-de-l-espace-electromagnetique_952453/)
- **A collective feminist approach:** [Open Weather](https://open-weather.community/)

## Selena Savić

*Author of* Radio Explorations.

**Your book *Radio Explorations* is a fascinating blend of disciplines, spanning from architecture to machine learning. How did you become interested in radio waves in the first place?**

Artists, engineers and architects have been looking at radio waves from a variety of perspectives. While I was working at ATTP (Architecture Theory and Philosophy of Space) in Vienna, I became interested in the materiality of technology and data. That's where this attempt to gather an interdisciplinary outlook on the topic came from.

I worked with a programmer and developer, Carl Coltena, to investigate how men (mostly men) around the world record and collect radio signals. He would look at the signal waterfall on a screen and, just from its shape, could tell me where it came from, what kind of environment it was in, what kind of signal it was, and so on. The signals were very embodied. It's crazy: we live in a world permeated by electromagnetic signals, yet it's as if we were blind to them.

**In the world of AI, or at least in the science I'm most familiar with, a "black box" is an algorithm, more specifically a neural network. In your book's introduction you talk about another kind of black box, which goes back to the post-WWII definition of Wiener and the cybernetic theorists, later described by Latour as "the old kind of black box." What is a black box to you? And what do you mean by "what happens if we open it and find nothing there"?**

The black box is a useful concept: a thinking tool, a trick. Back in the '50s and '60s, in the era of cybernetics, it was a liberating tool: it let you enclose certain processes by looking only at the input and the output. It freed whoever was using an apparatus from the responsibility of knowing what was inside the box, and let them believe it was reliable. It was also about delegation, since the cybernetic thinkers were much more interested in theoretical computational frameworks than in the engineering behind them.

The black box can also be interpreted in very different ways. In some pedagogical circles, for example, it's perfectly acceptable to talk about a child's brain as a black box, a useful concept for separating what's inside from what's outside. I somewhat disagree with this notion. I think that when the teacher opens the black box of my kid, she'll find nothing there... apart from a brain.

The black box is a secret, a mystery. It's both a tool of power and a thinking tool, a form of resistance to the idea that you can open everything up. Opening the black box is a demand for accountability, but maybe we should be looking at something else instead. Keeping the ambiguity intact is sometimes what allows us to keep on living. You can never arrive at purity; chasing it would be exhausting.

**Your interview with Douglas Kahn, author of *Earth Sound Earth Signal*, is a poetic description of radio signals emanating from natural phenomena: lightning, the ionosphere, the Earth itself, at the lowest frequencies, in the hertz range. It opens up a line of research into elemental media studies that I'm very interested in exploring. What makes his work important to you?**

Douglas Kahn is one of the first, and rare, people to theorise long-range radio signals in the field of art. It's extremely important to underline that he didn't approach them scientifically, but artistically: producing sounds and interacting creatively with natural electromagnetic signals.

I think this is worth noting because in science, new works and new theories don't need to be justified; their place in our rational culture is ensured by the way the world currently works. In art, however, works have to fight for a place and a space, and everything has to be rigorously justified.

**Pirate radio historically began as an act of resistance against cultural regulation. Radio has always been used during protests; it's often the only way to communicate in remote areas; radio spoofing is common in war zones; and low-frequency mesh networks offer a decentralised way to spread information outside centralised control. The ocean, as an unoccupied territory, could be seen as a natural site for resistance and piracy. You don't investigate this spatial relationship directly in the book, but you do discuss resistance through feminist theory. Can you expand on that?**

Yes. In my article (Savić 2022) I talk about resisting the dominant understanding of data as something discrete, and treating it instead as relational and material. It's also a resistance to the idea that everything must have a purpose, to the instrumentalisation of physics itself. Hertz, when he first produced and detected radio waves, famously said he didn't think they would ever have any practical application.

Something interesting I've noticed about decentralised networks, from taking part in workshops where you build your own DIY mesh network, is how the technology keeps people occupied simply with the act of seeing and reaching each other.

WWII is full of this kind of radio resistance: clandestine listening, clandestine broadcasting, information moving against the control of the occupying power. At the end of the war, when the partisans were liberating cities from the fascists (on Vis, in Croatia, for example), the first thing they did was take the hills where the radio antennas stood, to take over communication. People also reportedly kept illegal radio receivers specifically to listen to broadcasts from the other side, as an act of informational resistance under occupation. Later, pirate radio took on a different but related role: giving a voice to under-represented communities that mainstream broadcasting excluded.

Another good historical example is the Soviet Union's **Duga** system, built in the 1970s. It was a massive over-the-horizon radar array, nicknamed the "Russian Woodpecker" by shortwave listeners worldwide because of the rhythmic tapping its signal produced across the HF bands. It wasn't a known or publicly acknowledged technology at the time. Its existence was pieced together largely by amateur radio operators who kept hearing this unexplained interference and started speculating (some thought it was Soviet mind control, others weather manipulation) until hobbyists correctly identified it as a radar system, well before any government officially confirmed it. It's a nice case of a secret piece of Cold War infrastructure being partially "opened" not by spies or journalists, but by amateurs who were simply annoyed by interference on their radios.

**Amateur radio communities have definitely driven real technical advances. I'm looking into amateur communities who record long-range radio signals and try to push their range as far as possible, but I mostly find US-centric references.**

There's a special kind of hell reserved for this kind of observation. It's almost always white men with their high-tech instruments and their free time. They venture out into the world, record these signals in an amateur, passive way, and then put them online.

I'm not trying to condemn them for it. I think everyone should be aware of the signals that permeate the space we inhabit, and everyone should go out and build their own antenna, if only to understand how radio communication actually works and to become intellectually independent of it as a black box. But the fact remains that radio amateurs today are, very often, white American men.

## Radio Otherwise

*Monai de Paula Antunes, Kate Donovan and Niko de Paula Lefort.*

**How did you become so interested in radio? What inspires you about it?**

**Kate:** For me it started with relations: relations with the environment, but also with people. We began this as a seminar in 2021, and slowly it became Radio Otherwise. I was working within a radio community and doing sound art, and I started thinking about waves, about materiality, about connection. Different species perceive the electromagnetic spectrum in completely different ways, and that's something I kept coming back to.

My master's thesis was on the Anthropocene, on human-generated material. We talk endlessly about concrete and plastics, but we almost never think of electromagnetism as part of that same story. I was also drawn to feminist practices, to the non-Western origins of radio, and more specifically to amateur and pirate radio.

Then there's the Titanic, the disaster that effectively started the regulation of the radio spectrum. Women were often blamed for these kinds of disasters, and the way women's and men's voices were treated on air is interesting in itself. Women were considered unable to handle a disaster, and were largely pushed out of the field.

**Monai and Niko:** We're all over the place, really, because radio gives you that possibility. As an artist group we've been playing around with it for a while, but at some point it's nice to become more concrete: to choose where you want to listen, which frequency, which part of the spectrum. You hear very different things depending on where you are. On the islands around Helsinki it's completely different from an urban environment. It opens up another cartography entirely.

**Radio seems to be fading in the digital era. Why do people still use it, and how is amateur radio regulated?**

There's a whole radio community, and within it a female voice might get no attention, or more attention, depending on the space. A huge part of amateur radio is simply about listening. People announce their call sign, and if you pick it up, you send them a card confirming the reception. It's all about the strength of the signal, its clarity, and the distance it has travelled.

Amateur radio has its own regulations, but they're largely upheld through self-policing. If someone isn't playing by the rules, they get reported by the community itself.

**Do you visualise radio waves? If so, how?**

**Kate:** I don't know if I visualise them at all. When I try, I feel it's already a simplification.

**Monai:** When I try, I think of something very complex, a kind of micro-environment. It's almost too complex to properly imagine.

**Together:** We often think of bioacoustic soundscapes. Every living body carries its own signal. A garden is a good parallel for us, because it's a complex ecosystem where everything depends on everything else. We like to bring radio into that same kind of relation, even on the ocean.

**Do you know of any works that bring together radio waves and the sea?**

Pirate radio in the 1960s was all about boats, going offshore, into a kind of no man's land. Even the name "pirate radio" comes from that.

**What's the easiest way to build a listening device I could bring on a boat? What about antennas?**

For a VLF antenna, we can send you the recipe, but you'll probably only end up listening to the ionosphere.

The crystal radio is the simplest receiver there is: just one diode, plus a ground connection. You can add a coil, which works as the tuning coil. There's an old book on this, too. You should also look at Ioana Vreme Moser, an artist working with radio, connected to the Locus Sonus project in Aix-en-Provence and Marseille.

**Kate:** My advice would be to buy a CB (a Citizens Band radio, the hardcore walkie-talkie type). Legally, you're allowed to just talk into it.

### References

- **Sonic cyberfeminism:** [soniccyberfeminism.wordpress.com](https://soniccyberfeminism.wordpress.com/2018/08/19/sonic-cyberfeminism/)
- **An artist using CB to inject queer messages into the truck-driver network:** [Wave Farm archive](https://wavefarm.org/wf/archive/whbmk2)
- **Building a crystal radio, and feminist readings:** [shared folder](https://drive.google.com/drive/folders/1kev9TGelkhxEGzNugfv_MDBovVbsIyVH)
