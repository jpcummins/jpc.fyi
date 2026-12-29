+++
date = '2026-12-29T12:30:36-08:00'
draft = false
title = 'Not your entropy, not your coins'
image = '/images/not-your-entropy-not-your-coins/xorbit.jpg'
images = ['/images/not-your-entropy-not-your-coins/xorbit.jpg']
+++

When I first heard about the Coldcard vulnerability this summer, my heart dropped. For a brief moment, I thought I'd lost everything.

I owned an affected Mk3, and like any sufficiently paranoid Bitcoiner, I'd gone to considerable lengths to geographically distribute my keys. This was a fantastic security precaution right up until the moment I needed immediate access to them. Of all the attack vectors I'd considered when designing my custody arrangement, this one hadn't made the list.

After the initial panic subsided, I was reasonably confident my bitcoin was safe. I'd generated my own entropy and imported the resulting seed words into the Coldcard. Nevertheless, *reasonably confident* wasn't going to cut it. Fortunately, I was able to put together a new multisig wallet and move my bitcoin relatively quickly.

Then I remembered a friend to whom I'd recommended a Coldcard. He also had an Mk3. In a rather spectacular violation of practically every piece of Bitcoin security advice I've ever given anyone, he texted me a photograph of his seed phrase, and I helped him move his funds to safety. Please don't do this.

Meanwhile, at [Unchained](https://www.unchained.com/), where I work, this was a five-alarm fire. We worked diligently to help clients secure their bitcoin as quickly as possible. We even built first-class support for [MARA's Slipstream](https://help.unchained.com/should-i-use-slipstream-to-submit-my-transaction) into our platform so clients could submit transactions directly to a miner without exposing them to the public mempool. Under certain circumstances, the very act of moving bitcoin out of a vulnerable wallet could expose it to theft before the transaction confirmed.

It was a hell of a month.

## An increasingly unpopular opinion

I believe 95% of people shouldn't hold bitcoin themselves.

I've spent the past eight years working professionally in Bitcoin, first at Kraken, then Swan, and now Unchained. During that time, I've witnessed an incredible increase in the number of people holding bitcoin and a deeply depressing increase in the number of people losing it.

There are countless ways to lose your bitcoin, but in my experience, the overwhelming majority involve human error. I've seen far too many people fall victim to incredibly convincing social engineering attacks. You can implement passkeys, enforce strong passwords, introduce withdrawal delays, plaster warnings all over your application, and build elaborate fraud detection systems. It's astonishing how easily a sufficiently convincing phone call can circumvent all of those efforts.

What's particularly infuriating is how frequently the perpetrators are completely amoral kids who have little fear of getting caught and couldn't care less that they've just stolen someone's life savings. They'll even have a good laugh about it afterward. If you haven't listened to [Junseth's interview with a social engineering hacker](https://soundcloud.com/junsethsworld/episode-74-interview-with-a-social-engineering-hacker), I highly recommend it. It's equal parts fascinating and infuriating.

It pains me to have arrived at this conclusion. I've been enamored with Bitcoin for a long time, initially as a nerdy side quest and eventually, after succumbing to the Bitcoin podcast and meme industrial complex of 2017, as a monetary asset that aligned remarkably well with my libertarian and objectivist leanings. The ability to independently secure my wealth without the permission or cooperation of a third party was an enormous part of that appeal. It still is.

These days, I'm considerably more pragmatic about it. For most people, I think collaborative custody is a far better arrangement. I happen to know [a company that does this remarkably well](https://www.unchained.com/), although my objectivity on the subject is questionable.

I think self-custody is a journey. There's absolutely nothing wrong with starting with a reputable custodian, graduating to collaborative custody, and eventually taking full custody once you've developed the knowledge and confidence to do so.

What made the Coldcard incident particularly unsettling was that you could have spent years developing that knowledge, followed every recommended security practice, and still lost your bitcoin.

## Don't trust, verify

I highly recommend reading [Coinkite's postmortem](https://blog.coinkite.com/reports/coldcard-seed-generation-incident-postmortem-2026-11-23.pdf). As a software engineer, I found it simultaneously fascinating and horrifying.

The short version is that a build integration defect caused Coldcard's seed generation code to call MicroPython's general-purpose pseudorandom number generator instead of the intended STM32 hardware random number generator. The firmware compiled successfully, the device generated perfectly valid BIP-39 mnemonics, and from the user's perspective, everything worked exactly as advertised.

What struck me while reading the postmortem was how many things Coinkite had done right. They had open-source firmware, reproducible builds, signed releases, automated tests, independent security reviews, and even statistical testing of their random number generator's output. What they hadn't verified was which random number generator the shipping firmware was actually using.

I've written enough software over the years to know that I'm perfectly capable of making a mistake like this. In fact, I suspect I would have been quite pleased with myself for having implemented many of the safeguards they already had in place.

The whole experience left me questioning some of my own assumptions about Bitcoin security. I'd spent an embarrassing amount of time researching hardware wallets, multisig configurations, and geographically distributed backups, yet I'd given comparatively little thought to the 32 bytes of randomness upon which so much of that security depended.

*Don't trust, verify* is a pretty common refrain in Bitcoin circles. I'm rather fond of it myself. But when it comes to entropy, how exactly do you go about verifying it?

## Just roll some dice

I'm a big fan of dice. There's something incredibly satisfying about using technology that's been around for thousands of years to secure what I consider to be the most technologically sophisticated monetary system ever created.

Roll a six-sided die 100 times and, assuming fair and independent rolls, you've got approximately 258.5 bits of entropy. Hash the resulting sequence with SHA-256 and you've got everything you need to generate a 24-word BIP-39 mnemonic. Better yet, you can independently reproduce the result using an entirely different implementation.

Whenever I bring up dice, someone inevitably raises concerns about manufacturing imperfections, rounded corners, uneven weight distribution, and the relative merits of casino-grade dice.

Personally, I'm considerably less concerned about the manufacturing tolerances of a six-sided die than I am about the increasingly sophisticated surveillance equipment I've voluntarily installed throughout my home.

How many microphones are within earshot of your desk? How many cameras? How many of those devices are connected to the internet?

Lately, I've been watching people use off-the-shelf AI models to pull off things that would have sounded like science fiction a couple of years ago: [figuring out what someone is writing just by tracking the movement of their hand and pen](https://x.com/EvanLuthra/status/2132801455040184781), [reading lips from thirty-year-old silent footage](https://x.com/marckessner/status/2133580814440910946), and [reconstructing cross-cut shredded documents](https://x.com/valsmith77/status/2136227315101110359) from a single overhead scan in twenty minutes.

Even if no camera has a direct view of the paper on which you're recording your dice rolls, can it see your hand moving the pen? Can it catch you mouthing numbers or seed words under your breath? And how confident are you in your paper shredder once you're finished? Until fairly recently, worrying about any of that while generating Bitcoin keys would have sounded a little unhinged.

Obviously, there's a considerable difference between impressive demos and reconstructing an entire sequence of 100 dice rolls. But given the pace of advancement in AI, I'm increasingly uncomfortable making assumptions about what information can be extracted from seemingly innocuous recordings or physical scraps.

A recording that's relatively useless today could be considerably more revealing five years from now. I fully intend to still own my bitcoin five years from now.

Which got me thinking. If I'm concerned about the reliability of hardware random number generators and the privacy of my dice rolls, why wouldn't I use both?

## Introducing xorbit

I've spent some of my spare time building [xorbit](https://github.com/jpcummins/xorbit), a small, open-source hardware device that mixes physical dice rolls with hardware-generated randomness to produce 24-word BIP-39 mnemonics completely offline.

Before going any further, I should be clear about who this is for. If you're in the 95% of people who probably shouldn't be holding their own keys, you definitely shouldn't be assembling DIY entropy hardware. xorbit is built for the technical 5% who have already graduated to full self-custody and have reached the point where trusting a black-box random number generator no longer sits right with them.

With that audience in mind, I've deliberately kept the scope of the project small. It doesn't manage a wallet, derive addresses, or sign transactions. Once you've generated your mnemonic, its job is finished.

Building it as a small, dedicated hardware device was equally deliberate. You should never generate or reveal a seed phrase on an internet-connected computer, and even an air-gapped laptop introduces far more complexity than this task calls for. Keeping both the hardware and the software minimal shrinks the surface area of risk as much as possible.

I also wanted to build something using generic, off-the-shelf hobbyist components available from a wide variety of retailers. I've always found it a little absurd that purchasing a device intended to protect your financial privacy often involves providing your name, home address, and contact information to a company whose customer database is effectively a directory of Bitcoiners.

The standard build consists of two components.

- A Raspberry Pi Pico 2 with pre-soldered headers.
- A Waveshare Pico-LCD-1.14 or Pico-LCD-1.3 display.

Plug one into the other and flash the firmware. No soldering or custom circuit boards required. As far as the retailer is concerned, I could be building a particularly underwhelming weather station.

{{< figure src="/images/not-your-entropy-not-your-coins/xorbit.jpg" alt="xorbit two-board build: back showing the Raspberry Pi Pico 2 on the left and front showing the Waveshare Pico-LCD-1.3 running the 2-source dice entry screen on the right" caption="The standard two-board xorbit build: Raspberry Pi Pico 2 on the back (left) and the Waveshare Pico-LCD-1.3 running the 2-source dice entry screen on the front (right)." >}}

That same thinking is what led me to the Pico 2. Unlike a standard Raspberry Pi, it's a simple microcontroller that doesn't even run Linux. There's no operating system, no background processes, and very little code standing between the hardware and the seed words on the screen. On top of that, it happens to be an excellent fit for this application: no Wi-Fi or Bluetooth radios, an onboard hardware true random number generator (TRNG), Secure Boot support, and a hardware SHA-256 accelerator that xorbit uses to double-check software hashing results. And you can get it all for about $20 or less on Amazon or at your local Micro Center.

The name xorbit comes from the bitwise exclusive OR operation, which has a particularly useful property when combining independent sources of randomness. If one input is uniformly random and remains secret, the resulting output remains uniformly random, even if the other input is entirely predictable. It's a well-established technique in cryptography—analyzed in [RFC 4086](https://datatracker.ietf.org/doc/html/rfc4086#section-5.1) and standardized in [NIST SP 800-90C](https://csrc.nist.gov/pubs/sp/800/90/c/final)—so long as the sources are genuinely independent and neither can observe or influence the other.

If the hardware random number generator turns out to be defective, I've still got my dice rolls. If someone manages to observe every single one of my dice rolls, I've still got the hardware random number generator.

{{< xor-demo >}}

And because I clearly couldn't leave well enough alone, I've designed an [optional pass-through PCB](https://github.com/jpcummins/xorbit/tree/master/hardware/xorbit-rng90) that sandwiches between the Pico 2 and the display, adding a dedicated Microchip RNG90 for a third independent entropy source.

{{< figure src="/images/not-your-entropy-not-your-coins/xorbit-rng90.jpg" alt="xorbit RNG90 Rev A add-on board by itself on the left and sandwiched between the Raspberry Pi Pico 2 and Waveshare Pico-LCD-1.3 in a three-board stack on the right" caption="The optional xorbit RNG90 Rev A add-on board (left) and sandwiched between the Pico 2 and Waveshare display (right)." >}}

Does this make an already sufficiently random number more random? No. It does, however, give me fewer reasons to lose sleep over any individual entropy source failing.

Naturally, all of this assumes the firmware faithfully combines those inputs. A malicious implementation could simply discard all three and display a predetermined mnemonic. Which brings us right back to verification.

## Keeping myself honest

One of the things I wanted to accomplish with xorbit was to make it relatively easy for someone to evaluate the hardware sitting on their own desk. To that end, I've included a separate firmware image that allows you to collect samples from each of the hardware random number generators and analyze them using statistical testing tools such as `ent`, PractRand, and the NIST test suites. I've also written a [bench testing guide](https://github.com/jpcummins/xorbit/blob/master/firmware/docs/BENCH_TESTING.md) for anyone interested in going down that particular rabbit hole.

I ran the full three-tier test suite against my own three-board build over roughly 25 hours of continuous operation, capturing about 180 megabytes of random data from both chips individually and mixed together. Across more than 2.6 million reads and 1,000 hardware resets, neither chip reported a single error or repeated block.

- **Balance and restart checks (`ent` and NIST SP 800-90B):** Restarted the Pico 2's built-in generator 1,000 times to verify it doesn't wake up in a predictable state, and measured its conservative unpredictability. Both chips passed cleanly, with the Pico 2 delivering more than 2.5× the raw randomness xorbit needs to produce a full-strength 256-bit output.
- **Full statistical battery (NIST SP 800-22):** Tested 100 independent one-million-bit streams across 188 standard checks. Both the combined output and the mixed Pico 2 output passed 188/188; the standalone RNG90 passed 185/188, with the three misses each falling one stream short of the cutoff—normal statistical noise when running nearly two hundred tests at once.
- **Overnight stress test (PractRand):** Ran 64 megabytes from the RNG90 and 16 megabytes each from the mixed Pico 2 and combined streams through PractRand's suite, which hunts for subtle bias and hidden patterns. All three completed with zero anomalies.

There are some pretty significant limitations to what you can learn from these tests. A deterministic pseudorandom number generator initialized with a publicly known seed can produce statistically beautiful randomness while being entirely predictable.

And, of course, there's a rather glaring irony in my approach. Having just read a postmortem about a hardware wallet whose firmware was inadvertently calling the wrong random number generator, I've written an entirely separate piece of firmware to test mine.

xorbit also supports reproducible builds, signed releases, and a dice-only mode that allows you to independently reproduce the resulting mnemonic using other implementations, including SeedSigner and Coldcard. I'm interested in exploring additional ways to verify the entire entropy generation process, particularly in the production firmware, and would welcome some help from people considerably more knowledgeable about this stuff than I am.

## So, should you use it?

Probably not yet. xorbit is still in beta, and I'd discourage anyone from using it to secure real funds at this stage, even as a single key in a multisig wallet. It would be pretty hypocritical of me to spend an entire blog post questioning the trust I've placed in hardware manufacturers only to turn around and ask you to trust some guy on the internet with a Raspberry Pi.

What I'd really love is for you to build one. Read the source code, test the hardware, question my design decisions, and tell me where I've made stupid assumptions. The entire project, including the firmware, hardware designs, and testing documentation, is [open source and available on GitHub](https://github.com/jpcummins/xorbit).

With all the discussion surrounding post-quantum Bitcoin, I suspect many of us will be revisiting our wallet infrastructure and key management practices in the coming years. I'd love to see more experimentation with independently verifiable entropy generation in anticipation of that.

I've thought quite a bit about that sinking feeling I had when I first heard the news about Coldcard. The one thing that gave me some comfort in those initial moments was knowing that I'd generated my own entropy. It was a decision I'd made years earlier, largely out of an abundance of caution, without ever seriously entertaining the possibility that it might save me from a catastrophic loss.

I still intend to use hardware wallets. I still intend to geographically distribute my keys. And I'm sure I'll continue to find increasingly elaborate ways to inconvenience myself in the name of Bitcoin security.

But I don't think I'll ever be comfortable outsourcing the generation of my entropy again.

If you feel the same way, I'd love your help putting [xorbit](https://github.com/jpcummins/xorbit) to the test. You don't even need the hardware on your desk to contribute. Clone the repository, point your favorite AI tools at the codebase, and ask them to tear it apart. Have them audit the firmware, verify what the build pipeline actually compiles, hunt for subtle edge cases, and poke holes in the threat model. Because the codebase is deliberately small, it's well suited for deep, adversarial AI review, and I want as many people trying to break it as possible before anyone trusts it with real bitcoin. If you or your agents turn up anything questionable, please open an issue on GitHub or send me an email.

**Not your entropy, not your coins.**
