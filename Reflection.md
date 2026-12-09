## Reflection Questions:

Walk through your mapping qc and featureCounts output. From STAR, what fraction of reads mapped uniquely, unmapped, and multimapped? Is anything in those numbers a red flag, and how would you know? For featureCounts, what percent of reads have features (assigned), unassigned due to multimapping, unassigned due to lack of a feature, and unassigned due to abiguity? What do each of these categories mean? Is anything in those numbers a red flag, and how would you know?

<img width="499" height="133" alt="image" src="https://github.com/user-attachments/assets/eab9919a-44c4-402f-a2d3-b50f3fb20d68" />
<img width="540" height="134" alt="image" src="https://github.com/user-attachments/assets/7bf2cd05-1045-4362-908c-9a234a905997" />

As shown in the attached datasheets, sample SRR13615653 (Ctrl) has 56762472 total reads, which is approximately 3x more sequencing depth than the others. This could cause this point to be an outlier on the PCA plot.


Look at your PCA or sample-distance plot. Do the samples group by treatment? If a replicate misbehaves in an RNASeq analysis, what would you do about it in a real project and what are the consequences of dropping it?

The samples do not group by treatment- control and obese samples are distributed throughout. If a replicate misbehaves you can throw it out, but you are potentially manipulating your results.
Counting reads per gene requires an annotation. Name one specific way your annotation choice (its completeness, how it handles isoforms, how reads on feature boundaries are assigned) could change which genes come out significant.

Different isoform annotations can change gene-level counts, which changes fold-change estimates, p-values, and ultimately which genes are declared significant.

## Individual project plan:
### Central question: Is the DNPS pathway expressed differently in obese females compared to control “healthy” females?
To answer this question, I was going to assess counts of DNPS enzyme mRNA transcripts found in the data. HOWEVER- the datasets did not have any enzyme transcripts present when searched via ENSEMBL ID :((
Instead, I made the executive decision to pivot and use the KEGG_GSEA_dotplot.pdf generated to extract a meaningful result that can tell us something similar and may be helpful down the line. This plot (screenshot below) shows the AMPK signaling pathway is suppressed in obese females compared to healthy control females, with approximately 100 counts and a p.adjust value of about 1e -03. This result furthers our hypothesis that (potentially DNPS) activation of the AMPK pathway is crucial in regulating the metabolic environment, and its inhibition is likely contributing to this disease.
<img width="870" height="579" alt="image" src="https://github.com/user-attachments/assets/5ecc8104-d30d-44bb-bb3e-0fc97bd4d167" />
