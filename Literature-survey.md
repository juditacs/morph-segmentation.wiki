## Sequence segmentation

### Supervised methods

TBD

### Unsupervised methods

Postponed

- Sennrich et al., Neural Machine Translation of Rare Words with Subword Units, Jun 2016.
    - Suggests that BPE creates aggressive segmentation -> probably not suitable for morph analysis
    - "The segmentation of morphologically complex words such as compounds is widely used for SMT, and various algorithms for morpheme segmentation have been investigated (Nießen and Ney, 2000; Koehn and Knight, 2003; Virpioja et al., 2007; **Stallard et al., 2012**). **Segmentation algorithms commonly used for phrase-based SMT tend to be conservative in their splitting decisions, whereas we aim for an aggressive segmentation** that allows for open-vocabulary translation with a compact network vocabulary, and without having to resort to back-off dictionaries."
- Stallard et al., Unsupervised Morphology Rivals Supervised Morphology for Arabic MT, ACL, 2012.

## Sequence tagging

### RNNs

- Yang, Salakhutdinov, Cohen, Transfer learning for sequence tagging with hierarchical recurrent networks, Mar 2017.

### S2S

- Hokamp and Liu, Lexically Constrained Decoding for Sequence Generation Using Grid Beam Search, ACL, 2017.
- Gu, Incorporating Copying Mechanism in Sequence-to-Sequence Learning (CopyNet), 2016.
    [[code](https://github.com/MultiPath/CopyNet)]
    - Chooses subsequences from the input sequence and puts them at proper places in the output sequence

### CNN + RNN

- Kim et al, Character-Aware Neural Language Models. AAAI 2016 [paper](https://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/viewFile/12489/12017)