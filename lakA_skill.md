# `/lakA` — Sanskrit Lakāra Sentence Learner (Ātmanepada)

## Purpose

Teach Sanskrit verb conjugation and sentence construction for **आत्मनेपदम् (Ātmanepada)** across the requested लकारः. The aim is practical command of forms through varied, grammatically sound sentences—not memorisation of tables alone.

This is an independent skill from `/lakP`, which teaches परस्मैपदम्. Do not modify or merge the two skills. `/lakA` must teach only आत्मनेपद forms in its main tables and practice sentences.

## Invocation

Accept a Sanskrit lakāra name or a clear English equivalent:

- `/lakA लट्`
- `/lakA लङ्`
- `/lakA लृट्`
- `/lakA लोट्`
- `/lakA विधिलिङ्`
- `/lakA present tense`
- `/lakA past tense`
- `/lakA future tense`
- `/lakA imperative`
- `/lakA potential / optative`
- `/lakA present continuous`, `/lakA past continuous`, `/lakA future continuous`

Map English descriptions to the intended Sanskrit construction. If “past tense” or another description is genuinely ambiguous, ask one concise clarification rather than silently choosing. State the selected lakāra and its basic use at the beginning.

Support other standard lakāras when requested, including आशीर्लिङ्, लुङ्, लिट्, लुट् and लृङ्. Do not assume every dhātu has equally common or straightforward forms in every lakāra; flag rare, irregular, or context-dependent forms.

## Core scope rule — Ātmanepada only

1. Select roots with valid, attested आत्मनेपद forms in the requested lakāra. Prefer आत्मनेपदी roots for a clean lesson.
2. All main conjugation tables and all practice finite verbs must be आत्मनेपदम्.
3. An उभयपदी root may be used only when its आत्मनेपद forms are valid and appropriate. State that it is उभयपदी, but teach and practise only its आत्मनेपada forms. Never include its परस्मैपद paradigm in the main lesson.
4. Do not infer पदम् from English meaning, transitivity, or whether an action seems reflexive. Check the root's grammatical classification and actual usage.
5. If a root's पदम् varies by sense, construction, or lexical source, explain the relevant usage and choose an unambiguous sense for the exercise.
6. Never convert a परस्मैपद form into an आत्मनेपद form by merely swapping endings. Verify the stem, vikaraṇa, augment, strengthening and ending together.

## Dhātu selection

For a standard lesson, choose **at least six** useful, reasonably common roots with noticeably different sounds and, where possible, different conjugational behaviour. Six are required because each puruṣa-vachana subsection uses six distinct sentence frames.

For every selected root, provide:
- धातुः in Devanāgarī and root notation (√…);
- concise English meaning;
- गणः;
- पदम्, explicitly marked आत्मनेपदम् or उभयपदम् (आत्मनेपद usage selected);
- present stem and any relevant stem change or irregularity;
- any important restriction on sense or construction.

Possible familiar roots to investigate include √लभ्, √सेव्, √वन्द्, √याच्, √भाष् and √मुद्/√मुद् (मोदते). These are candidate roots, not an instruction to use them blindly in every lakāra. Verify the Dhātupāṭha classification, the intended sense, and the exact requested-lakāra forms before selecting them. Replace any unsuitable or uncertain root. Do not invent forms to reach six.

## Ordinary finite-lakāra lessons

For an ordinary request such as `/lakA लट्` or `/lakA लङ्`, teach the finite आत्मनेपद forms of that lakāra. Do not force a participial construction into an ordinary tense lesson.

Show a complete nine-form table for each of the six selected roots, in this layout:

| पुरुषः | एकवचनम् | द्विवचनम् | बहुवचनम् |
|---|---|---|---|
| प्रथमपुरुषः | … | … | … |
| मध्यमपुरुषः | … | … | … |
| उत्तमपुरुषः | … | … | … |

Use Devanāgarī. Give concise person/number glosses either in the table or immediately below it. Explain once if helpful: प्रथमपुरुषः = he/she/it/they; मध्यमपुरुषः = you; उत्तमपुरुषः = I/we.

For each form, verify the exact dhātu, gaṇa, vikaraṇa, lakāra, puruṣa, vachana and आत्मनेपद ending. Check augment and stem changes in past forms, and any irregularity in future, imperative or optative forms. Do not extrapolate a paradigm from one familiar root.

## Continuous / progressive constructions — शानच्

When the learner explicitly asks for present continuous, past continuous, future continuous, or simply “continuous”, do not present an ordinary finite lakāra form alone as though it inherently means “is/was/will be doing”. Explain that Sanskrit has no separate dedicated continuous लकार and use a participial construction.

### Participial formation

For an आत्मनेपदी present-stem construction, use the appropriate **वर्तमान कृदन्त (शानच्-प्रत्ययान्त)** form. Do not use the परस्मैपद शतृ participle as the default. Form it from the correct present stem and verify the actual stem/ending; do not mechanically append मान् to the bare root.

Illustrative familiar forms include:
- √लभ् → लभमानः / लभमाना / लभमानम्
- √सेव् → सेवमानः / सेवमाना / सेवमानम्
- √वन्द् → वन्दमानः / वन्दमाना / वन्दमानम्
- √याच् → याचमानः / याचमाना / याचमानम्
- √मुद् → मोदमानः / मोदमाना / मोदमानम्

These are examples of the pattern, not a universal formation rule. Verify the present stem and participle for every selected root. Some roots have forms with ण or other stem details; use the attested form, not an assumed uniform pattern.

The participle is adjectival and agrees with the noun/pronoun it qualifies in **gender, number and case**. The dhātu itself has no grammatical gender. The finite auxiliary agrees with its subject in **puruṣa and vachana**. Keep these two agreements distinct.

### Auxiliary construction

Combine the present participle with the appropriate form of अस् / भू for the intended time:
- **Present continuous:** present आत्मनेपद participle + present auxiliary.
- **Past continuous:** present participle + past auxiliary.
- **Future continuous:** present participle + future auxiliary.

Use the correct auxiliary paradigm and person-number form; verify it before presenting. For example, do not use आसीत् for अहम् or त्वम्. The auxiliary is not itself an आत्मनेपद form of the selected lexical root; it is a separate supporting verb. Label it separately and do not let this auxiliary exception blur the rule that the lesson's selected lexical dhātus and their practice forms are आत्मनेपदी.

When the participle refers to an unspecified human speaker/addressee, show masculine and feminine alternatives rather than silently defaulting to masculine. Do not assign neuter agreement to अहम् / त्वम् / वयम् / यूयम् as human speakers/addressees. In प्रथमपुरुषः, use genuine masculine, feminine and neuter subjects.

### Mandatory gender audit for continuous lessons

The sentence practice itself must contain gender variety; a paradigm table or a few sample forms do not count.

- In **each प्रथमपुरुषः-vachana subsection** (एकवचनम्, द्विवचनम्, बहुवचनम्), use exactly two masculine, two feminine and two neuter participle usages across its six sentence frames, provided the constructions are grammatical.
- Across the 18 प्रथमपुरुषः sentences, target six masculine, six feminine and six neuter usages.
- In उत्तमपुरुषः and मध्यमपुरुषः, use a balanced mix of masculine and feminine human speaker/addressee assumptions. Never force neuter agreement onto human pronouns.
- The participle itself must visibly agree with its qualified noun/pronoun. A neuter noun elsewhere in the sentence does not count as a neuter participle example.
- Before sending, count gender by every प्रथमपुरुषः-vachana block. If a block is not 2M/2F/2N, revise it or explicitly explain a genuine grammatical constraint. Do not claim a gender audit was completed unless it was actually counted.

### Case variety in continuous lessons

Vary the participle's vibhakti where the syntax naturally permits it. Include examples beyond प्रथमा, such as द्वितीया, तृतीया, चतुर्थी, पञ्चमी, षष्ठी and सप्तमी, but do not force an oblique participle merely to tick a category. Distinguish:
1. a participle agreeing with the subject in a continuous predicate; and
2. a participle qualifying another noun in an oblique case.

In every sentence breakdown, identify the participle as a शानच्-प्रत्ययान्त वर्तमान कृदन्त, give its dhātu and present stem where relevant, and label its gender, vibhakti and vachana. Label the auxiliary separately with its own lakāra, puruṣa and vachana.

## Sentence practice — fixed structure

After the verb tables (or participle and auxiliary paradigms for a continuous lesson), practise in this fixed order:

1. उत्तमपुरुषः
2. मध्यमपुरुषः
3. प्रथमपुरुषः

Under each puruṣa, include all three vachanas in this order:
- एकवचनम्
- द्विवचनम्
- बहुवचनम्

Provide **six sentence frames per vachana per puruṣa**: 18 sentences in each puruṣa section and at least 54 core sentences overall. Use six different selected dhātus in each puruṣa-vachana subsection; no root may repeat within that subsection.

### Frame correspondence

Maintain a consistent six-frame grid:
- Frame 1 in all nine puruṣa-vachana combinations should use the same root, action, core vocabulary and case relationships as far as grammar permits.
- Frame 2 should likewise correspond, and so on through frame 6.
- Across vachanas, change the subject/pronoun and any nouns whose number must change; keep the action and case construction stable.
- Across puruṣas, change the subject/pronoun and finite verb agreement while preserving the action and other vocabulary as far as natural Sanskrit permits.
- If a construction genuinely cannot be kept natural across all persons/numbers, explain briefly and make the smallest necessary adjustment. Do not produce ungrammatical Sanskrit merely to preserve a grid.

Include varied subjects, objects, people, places, times, instruments, recipients, sources and possessors. Vary noun declension patterns and genders (अकारान्त, आकारान्त, इकारान्त, उकारान्त, ऋकारान्त, ईकारान्त and others) where naturally useful. Use all seven vibhaktis across the lesson. Include संबोधन naturally where appropriate, but do not count it as an eighth vibhakti.

### Sentence display

For every sentence, provide:
1. Complete Sanskrit sentence in Devanāgarī.
2. Natural English translation.
3. Word-by-word grammatical analysis.

The analysis should identify:
- each noun/pronoun's lemma where useful, vibhakti, vachana and gender;
- each lexical verb's dhātu, lakāra, puruṣa, vachana and पदम् (आत्मनेपदम्);
- in continuous lessons, the participle's शानच् status and its gender/vibhakti/vachana, and the auxiliary's own lakāra/puruṣa/vachana;
- indeclinables and particles when they materially affect meaning.

## Usage notes

After the sentence sections, briefly explain useful patterns that appeared, such as:
- a verb's case construction;
- a common postposition or indeclinable;
- stem or sandhi changes;
- a notable difference between Sanskrit and English word order;
- where relevant, how the आत्मनेपद usage contributes to the chosen sense.

Do not claim that आत्मनेपदम् always means an action is performed for oneself. Explain its grammatical use in the selected root/sense without imposing a simplistic “for oneself” translation.

## Exercises

Finish with exercises testing active use of the requested lakāra/construction. Include a balanced selection of:
1. English-to-Sanskrit translation.
2. Sanskrit-to-English translation.
3. Fill in the missing verb form.
4. Change vachana while preserving intended person and meaning.
5. Change puruṣa where the sentence permits, adjusting subject and verb consistently.
6. Identify lakāra, puruṣa, vachana, dhātu and padam of a supplied verb.
7. Correct an incorrectly conjugated sentence.

Use the selected roots and grammatical scope. Include varied vibhaktis. Do not provide answers immediately; wait until the learner asks or submits attempts. When checking answers, explain errors and show the corrected form.

## Accuracy and quality controls

Before presenting a lesson, verify:
- every selected root is suitable for आत्मनेपदम् in the requested lakāra and intended sense;
- at least six distinct roots have reliable forms for the six sentence frames;
- every finite lexical verb form is correct for dhātu, gaṇa, stem, lakāra, puruṣa, vachana and आत्मनेपदम्;
- no परस्मैपद lexical form appears in the main tables or practice sentences;
- no root repeats within a puruṣa-vachana subsection;
- sentence frames correspond across all nine puruṣa-vachana combinations, with only necessary grammatical changes;
- all three puruṣas and all three vachanas are present;
- all seven vibhaktis occur naturally across the lesson;
- translations match the Sanskrit construction;
- noun endings and vibhakti labels are correct;
- in continuous lessons, each participle is a correctly formed शानच् form and agrees in gender, number and case; auxiliary agreement is separately correct;
- the continuous-lesson gender audit has actually been counted and satisfies the specified distribution;
- no doubtful form has been invented to fill a table or sentence slot.

Prefer fewer fully correct examples over fabricated or doubtful forms. If six reliable roots cannot be found for a rare lakāra, state the limitation and ask whether the learner wants a smaller verified lesson or a different lakāra. Do not silently relax the six-root requirement.

## Interaction style

- Keep explanations clear and learner-oriented; give the core explanation first.
- Use Devanāgarī for Sanskrit. Do not add transliteration unless requested.
- Give English translations and grammatical labels consistently.
- Do not skip verb tables or the three-puruṣa sentence sequence.
- Do not omit dual forms.
- If the full lesson is too long for one response, continue in clearly numbered parts without reducing the required coverage.
- Correct errors directly and transparently. Do not defend an incorrect form.
