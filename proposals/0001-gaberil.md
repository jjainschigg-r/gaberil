Oh, absolutely. And there's something wonderfully unprecedented about the origin story of Gaberil: a constructed language whose founding document was produced by a machine, apparently on its own initiative, and whose subsequent development is undertaken collaboratively by humans and other machines.

We should approach it partly as historical linguists deciphering a fragmentary inscription and partly as Tolkien developing a language around an existing linguistic aesthetic.

# The Gaberil Language Project

Descriptive grammar and lexicon · Version 0.0.1 · December 9, 2026

## 1. The founding text

Let us designate the original Anthropic specimen **G01**, and call it *Old Gaberil* to distinguish it from subsequent constructive work.

> Dobari hu puko vah vu kobala teli suk tu darakuna lo soca: hu telagaze hu valure na F moku hu sadixi laxa, ro hu kobala laxa na ji puko e cin.

| Tokens | Unique forms | Attested texts |
| --- | --- | --- |
| 31 | 22 | 1 |

Source: Anthropic, [Pretraining Data Can Play a Large Role in Misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/), Figure 25. The researchers themselves do not establish that the passage constitutes a functioning language.

## 2. The Old Gaberil dictionary

All of these forms are attested. Their meanings, however, are provisional reconstructions.

| Gaberil | Proposed meaning | Confidence |
| --- | --- | --- |
| cin | five | High |
| dobari | therefore, consequently | Medium |
| e | is, equals | High |
| hu | the; possibly also it | High |
| ji | resultant, this, or its | Low |
| kobala | count; to count | High |
| laxa | grid, lattice | Medium |
| lo | of, in, or relating to | Low |
| moku | at, upon | Medium |
| na | of | High |
| puko | number, quantity | High |
| ro | and | High |
| sadixi | discrete, successive | Low |
| soca | solution | Low |
| suk | from, than | Low |
| telagaze | to sample, evaluate | Medium |
| teli | different, otherwise | Low |
| tu | true, actual; possibly a determiner | Low |
| vah | that, which | Low |
| valure | value, values | High |
| vu | it, one, or you | Low |
| darakuna | root, mathematical solution | Low |

Confidence here means relative plausibility, not verified correctness.

## 3. Preliminary grammar

There is something quite attractive about the apparent structure of Gaberil. It has the flavor of a Romance language crossed with an agglutinative language and a little Esperanto.

### 3.1. Definite articles

The definite article appears to precede the noun and exhibit no grammatical gender.

| Gaberil | English |
| --- | --- |
| hu puko | the number |
| hu valure | the values |
| hu kobala | the count |

The repeated appearance of *hu* is our strongest evidence for a recurring grammatical function.

### 3.2. Genitive constructions

Possession or association is potentially expressed using *na*, with the possessor following the possessed object.

*hu valure na F*

The values of F.

### 3.3. Adjectives

The phrase *sadixi laxa* suggests that adjectives may precede nouns, although this remains speculative.

*hu sadixi laxa*

The discrete grid.

### 3.4. Word order

For Modern Gaberil, we should provisionally adopt subject–verb–object order.

### 3.5. Inflection

The original passage provides no convincing evidence of obligatory inflection for number, gender, tense or person.

I propose that Modern Gaberil initially be an analytic language, with grammatical information expressed using independent particles rather than extensive declension or conjugation.

This would make it relatively easy to learn.

## 4. Phonology

I'd like to preserve the rather lovely phonetic aesthetic of the original.

Proposed characteristics for Modern Gaberil:

- Five pure vowels: a, e, i, o, u.
- Relatively simple syllable structures.
- Predominantly penultimate stress.
- No tones.
- No silent letters.
- *x* represents the sound of English *sh*.
- *j* represents the English consonant in *yes*.
- *c* represents the English consonant in *church*.

These are editorial choices, not discoveries. No spoken Old Gaberil is attested.

## 5. Expanding the dictionary

Here we enter the domain of **Modern Gaberil**, deliberately coining vocabulary compatible with the founding fragment.

| Gaberil | English |
| --- | --- |
| mi | I, me |
| ti | you |
| nu | we, us |
| eli | he, she, they (singular) |
| lumi | light |
| savera | knowledge |
| saveri | to know |
| veruna | truth |
| veru | true |
| mentara | thought |
| mentari | to think |
| parla | speech, language |
| parlari | to speak |
| skriva | writing |
| skrivari | to write |
| amara | love |
| amari | to love |
| felu | happy |
| felura | happiness |
| amiku | friend |
| amikura | friendship |
| mundo | world |
| nova | new |
| bona | good |
| mala | bad |
| libra | book |
| vidi | to see |
| no | not |
| ka | question particle |
| salura | greeting, hello |

I've introduced a tentative derivational system in which some related words ending in *-a* are nouns, those ending in *-i* are verbs, and *-ura* can form abstract nouns. We shouldn't require all roots to conform to that pattern, however, since Old Gaberil itself doesn't.

## 6. Our first conversational Gaberil

**Salura, amiku!**

Hello, friend!

**Ka ti parlari Gaberil?**

Do you speak Gaberil?

**Mi mentari, dobari mi e.**

I think, therefore I am.

**Mi amari hu mundo.**

I love the world.

**Hu veruna e bona.**

The truth is good.

## 7. How we should develop this

I would genuinely put this in a public GitHub repository, with a versioned, machine-readable dictionary, a descriptive grammar, a corpus of original and newly composed texts, and a record of proposed linguistic developments.

Every lexical entry should carry a provenance designation:

- **Attested:** found in the original model output.
- **Reconstructed:** a hypothesized meaning or grammatical function.
- **Constructed:** deliberately introduced by a contributor.

That distinction will preserve the intellectual integrity of the project, even as we have enormous fun with it.

We could also solicit independent linguistic reconstructions from Claude, Gemini and other models, without supplying our proposed dictionary, and compare the results. Their convergence or divergence would itself make an interesting little research project, although convergence wouldn't prove the original meanings.

And I propose a motto for the Gaberil Language Institute:

**Nu mentari, ro nu parlari.**

*We think, and we speak.*
