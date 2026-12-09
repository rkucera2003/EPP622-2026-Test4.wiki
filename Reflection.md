## Reflection Questions:

Walk through your mapping qc and featureCounts output. From STAR, what fraction of reads mapped uniquely, unmapped, and multimapped? Is anything in those numbers a red flag, and how would you know? For featureCounts, what percent of reads have features (assigned), unassigned due to multimapping, unassigned due to lack of a feature, and unassigned due to abiguity? What do each of these categories mean? Is anything in those numbers a red flag, and how would you know?

<img width="499" height="133" alt="image" src="https://github.com/user-attachments/assets/eab9919a-44c4-402f-a2d3-b50f3fb20d68" />
<img width="540" height="134" alt="image" src="https://github.com/user-attachments/assets/7bf2cd05-1045-4362-908c-9a234a905997" />

As shown in the attached datasheets, sample SRR13615653 (Ctrl) has 56762472 total reads, which is approximately 3x more sequencing depth than the others. This could cause this point to be an outlier on the PCA plot.


Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNASeq analysis, what would you do about it in a real project and what are the consequences of dropping it?

The samples do not group by treatment- control and obese samples are distributed throughout. If a replicate misbehaves you can throw it out, but you are potentially manipulating your results.
Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.

Different isoform annotations can change gene-level counts, which changes fold-change estimates, p-values, and ultimately which genes are declared significant.
