Vyrn — Music Description Language Specification v1.0
Preface
Vyrn is not a natural language.
It is a sonic abstraction system.
Music = sequence. Composition = word chaining.
Ear = pattern decoder.
This document defines the phonology, syllable structure, semantic mapping, and generation principles of Vyrn.
Phonology and Symbols
1.1 Core Phonemes
Consonants (ünsüzler):
k, t, p, s, ʃ (sh as in ship), x (harsh guttural h as in loch), v, z, ʒ (zh as in measure), m, n, l, r (single tap/flap)
Vowels (ünlüler):
a, e, i, o, u, ø (rounded front vowel similar to ö in German but with more pursed lips)
1.2 Phonotactic Rules
Words: 3–5 syllables only
Onset: Must be CCV (consonant-consonant-vowel) or VCC (vowel-consonant-consonant)
No gemination: Identical consonants cannot be adjacent (e.g., no kk, tt)
Stress: Always penultimate syllable (second-to-last)
Meaning derivation: Syllable count + final two phonemes determine category and nuance
1.3 Reserved Endings (Semantic Anchors)
Final two phonemes → category
kt → pitch/note element
ps → rhythm/beat element
ʃv → melody/flow element
xm → harmony/chord element
vr → duration/timing element
zl → dynamics/intensity element
ʒn → emotion/expression element
ml → structure/form element
nr → silence/pause element
lk → repetition/cycle element
rp → tempo/speed element
st → timbre/tone color element
Morphology
2.1 Word Formation
Root: Generated from phoneme inventory, adhering to onset and no-gemination rules
Length nuance:
3 syllables = simple/basic
4 syllables = moderate/complex
5 syllables = intricate/extended
Vowel harmony: No strict harmony, but vowels influence subtlety (e.g., a/o/u = warm/dark; e/i/ø = bright/cool)
Consonant clusters: Initial CC must be stop/fricative + approximant/nasal (e.g., kt, ps, ʃv valid; kk invalid)
2.2 Semantic Types
Atomic: Single musical primitive (e.g., note, beat)
Compositional: Sequences form phrases
Parametric: No explicit generics; nuance via syllable count and phonemes
2.3 Constraints
w ∈ 3–5 = word syllable count
c ≠ c' (adjacent) = no repeated consonants
stress ∈ penult = fixed stress position
ending ∈ anchors = must match a reserved ending for validity
Word Definition
3.1 Atomic Word
Word = root + ending
Meaning = category(ending) + nuance(syllables + internal phonemes)
Example:
kavrikt (4 syllables, ends kt) {
category: pitch/note
nuance: high, bright, single instance (from ka-vri-kt; a/i = bright)
}
tøps (2 syllables? Invalid—must be 3+; adjust to tøpøps for 3) {
Invalid example; spec requires minimum 3.
Valid: tøpsøps (3, ends ps) → short sharp rhythm
}
3.2 Word Composition
Sequence = word . word . word
Interpretation = linear musical chain
Vyrn_Flow = w1 . w2 . w3  // sequential playback
Vyrn_Layer = w1 ⊕ w2  // parallel overlay (not in core; extension)
3.3 Parameterized Word
No ∀ generics; implicit via generation.
Example generator rule:
For high pitch: prefer i/e vowels in root
Intent System (Musical Context)
4.1 Context Declaration
Context {
I: instrument family
M: mood bias
S: scale system
D: duration scale
}
4.2 Instrument Family (I)
I = string   // violin/guitar-like
I = wind     // flute/clarinet
I = perc     // drums/percussion
I = synth    // electronic/synthesized
I = vocal    // human voice
I = hybrid   // mixed/blended
4.3 Mood Bias (M)
M = joyful   // bright vowels, fast rp
M = melanch  // dark vowels, slow vr
M = intense  // strong zl, complex ml
M = calm     // long nr, simple st
4.4 Scale System (S)
S = major
S = minor
S = modal    // dorian, phrygian, etc.
S = atonal   // no key center
S = micro    // microtonal
Example:
Context {
I = synth;
M = melanch;
S = minor;
}
4.5 Context Polymorphism
Word_Adaptive ∀ (Context C) {
if (C.M == melanch) {
append dark vowels (a/o/u)
} else {
use bright (e/i/ø)
}
}
Sequence System
5.1 Sequence Declaration
Seq (name) {
element id : word [nuance];
link src -> dst;
seq:id → Context  // sequence-level context
}
5.2 Element Definition
Seq Melody {
e1 : kavrikt { high };
e2 : tøps { sharp };
e3 : nr { brief };
e1 -> e2 -> e3;
}
5.3 Parametric Sequence
Seq (Loop) ∀ (int cycles, tempo speed) {
e1 : root;
e2 : repeat { cycles = cycles };
e3 : tempo { rp = speed };
e1 -> e2 -> e3 -> e1;
}
5.4 Sequence Composition
Seq_Full = Seq_A . Seq_B . Seq_C
Seq_Full = chain(Seq_A, Seq_B, Seq_C)
Phoneme Operators
6.1 Vowel Modifiers
a · o = warmer tone
e ⊗ i = brighter harmony
ø ⊕ u = blended timbre
6.2 Consonant Operators
k × t = sharper attack
s · ʃ = smoother flow
v ∇ z = gradient intensity
6.3 Duration Operators
vr ∫ vr = extended hold
nr ∫∫ = double pause
Composition Laws
7.1 Identity
Word_Empty = nr (minimal silence)
w . empty = empty . w = w
7.2 Associativity
(w1 . w2) . w3 = w1 . (w2 . w3)
chain(w1, w2, w3) = chain(chain(w1, w2), w3)
7.3 Commutativity (Conditional)
w1 . w2 ≠ w2 . w1  // order matters for sequence
w1 ⊕ w2 = w2 ⊕ w1  // layering commutative
7.4 Distribution
w1 . (w2 ⊕ w3) = (w1 . w2) ⊕ (w1 . w3)
(w1 ⊕ w2) . w3 = (w1 . w3) ⊕ (w2 . w3)
Generation Model
8.1 Word Generator
Gen (category, syllables) {
root = random_phonemes(onset rules, no gemination);
append ending(category);
return word;
}
8.2 Sequence Buffer
Buffer (Melody) {
layout = linear;
elements { word seq[]; }
}
Interpretation Shaders (Analogy to Compute)
9.1 Interpreter Kernel
Interp (Seq) {
Input { seq buffer; }
Output { audio stream; }
λ(Input) → Output {
for each word: decode(category, nuance);
synthesize();
}
}
Extensions
10.1 Polyphony
Layer (w1, w2) {
return w1 ⊕ w2;
}
10.2 Variation
Miss (default) {
return nr;  // silence on error
}
Validation (Test)
11.1 Assertion
⊢ (ValidWord) {
w = kavrikt;
assert syllables(w) ∈ [3,5];
assert ending(w) ∈ anchors;
}
Module System
12.1 Import
⟸ "vyrn/core/pitch.vyrn"
⟸ "vyrn/extensions/poly.vyrn"
12.2 Export
⟹ kavrikt
⟹ Seq_Melody
Generation Phases
Phoneme Selection → Root build
Ending Attachment → Category assign
Validation → Rules check
Nuance Inference → Vowel/consonant interpretation
Sequence Linking → Composition
13.1 Specialization Rules
If Context.I == synth: add electronic st endings
If Context.M == intense: increase zl words
Error Handling
14.1 Error Types
⊥_syllables = invalid count
⊥_gemination = repeated consonants
⊥_ending = unknown category
⊥_sequence = broken link
Variants
15.1 Conditional Generation
#if Context.M == joyful
use e/i vowels
#else
use a/o
#endif
Reflection
16.1 Metadata
Word (kavrikt) {
#category = pitch
#syllables = 4
#nuance = high bright
}
16.2 Query
info = reflect(kavrikt)
info.category  // pitch
info.nuances   // high, bright
Bindings
17.1 Python Integration
vyrn_word = vyrn.generate("pitch", 4)
vyrn_seq = vyrn.chain(words)
vyrn.synth(seq)  // to MIDI/audio
Backend Targets
18.1 MIDI
vyrnc word.vyrn --target midi --o melody.mid
18.2 Notation
vyrnc seq.vyrn --target sheet --o score.pdf
18.3 Audio
vyrnc seq.vyrn --target wav --o sound.wav
Standard Library (vyrn::core)
19.1 Pitch
namespace vyrn::pitch {
high = i/e vowels
low = a/o
Φ (sharp) ∀ (word w) → w with ʃ
}
19.2 Rhythm
namespace vyrn::rhythm {
Φ (short) ∀ (ps ending)
Φ (staccato) ∀ (t/p onsets)
}
Limitations
20.1 Size Limits
max_syllables = 5
max_sequence = 20 words
no recursion in sequences
20.2 No Dynamics Alloc
All words fixed at generation
Versioning
21.1 Version
#version Vyrn 1.0
21.2 Features
#ifdef Vyrn_Poly
// Layering supported
#endif
Formal Grammar (BNF)
        ::=  
        ::= {2,4}
    ::= ( | )
    ::=  ( "."  )*
      ::= "kt" | "ps" | ...
Design Philosophy
23.1 Principles
Word is Primitive — No sentences, only chains
Explicit Phonotactics — No ambiguity in build
Context First — Mood/instrument upfront
Phonemes Native — Sounds as semantics
Zero Natural Mimicry — Unlike any human tongue
23.2 Non-Goals
· Grammar trees
· Verb conjugation
· Full expressivity (bounded music only)
Conclusion
Vyrn is not just a music language.
It is a phonetic notation for sonic synthesis.
Every word is a note.
Every sequence is a score.
Every sound is a syllable.
Word . Seq . Context → Melody
EOF — Vyrn v1.0 Specification
Vocal. Yonder. Rhythmic. Notation.