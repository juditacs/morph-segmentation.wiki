### Supervised methods

TBD

### Unsupervised methods

- Sennrich et al., Neural Machine Translation of Rare Words with Subword Units, Jun 2016.
    - Suggests that BPE creates aggressive segmentation -> probably not suitable for morph analysis
    - "The segmentation of morphologically complex words such as compounds is widely used for SMT, and various algorithms for morpheme segmentation have been investigated (Nießen and Ney, 2000; Koehn and Knight, 2003; Virpioja et al., 2007; **Stallard et al., 2012**). **Segmentation algorithms commonly used for phrase-based SMT tend to be conservative in their splitting decisions, whereas we aim for an aggressive segmentation** that allows for open-vocabulary translation with a compact network vocabulary, and without having to resort to back-off dictionaries."
- Stallard et al., Unsupervised Morphology Rivals Supervised Morphology for Arabic MT, ACL, 2012.
