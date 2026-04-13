**Submit results for improvement**

Welcome. This platform enables you to contribute to the enhancement of the Glycan Image Extractor. Your curated submissions help refine our models and improve overall performance.

This tool supports the extraction and annotation of glycan images from open-access scientific literature as well as user-uploaded PDF documents. Your contributions support the long-term goal of building a unified and accessible repository of glycan structures.
This page includes **helpful hyperlinks**, **example images** and **step-by-step instructions** that will guide you through the process. You can also refer to the **FAQs** at the end for any questions you may have.

**Workflow Overview:**

By following the three steps outlined below, you can contribute to our community-curated repository of manually annotated glycan images:

1. **Review and label:** Mark each extracted glycan structure as **GOOD** or **BAD** based on the annotation quality.
2. **Correct and Update:** Update the annotated PDF and the corresponding TSV file to reflect corrections and add any missing annotations.
3. **Submit Curations:** Submit the finalized curated PDF and TSV files.

These annotations serve as gold-standard training data for our YOLO model and are essential for improving the accuracy and performance of the Glycan Image Extractor.

**Additional Guidance**


For a more detailed explanation of edge cases along with visual explanation of each step discussed below, please refer to [[Illustrative Examples for Community Curation of Glycan Extraction from Manuscripts]]

**Step 1: Manually Review and Validate Annotated Glycans**

On the result page of your manuscript, you will look at a page displaying all the figures from the document, along with the corresponding extracted glycans, each presented and annotated individually (Fig a). You now mark each extracted glycan **GOOD/BAD** by clicking on the **green/red arrow** next to the corresponding glycan structure for correct/incorrect annotation (Fig b). 

The detailed explanation on determining whether to mark annotations **GOOD/BAD** can be found under [Step 1.](Illustrative-Examples-for-Community-Curation-of-Glycan-Extraction-from-Manuscripts#step-1-manually-review-and-validate-annotated-glycans)

<table>
  <tr>
    <td align="center">
      <a href="https://drive.google.com/file/d/17LLXtJCXW278B6TpQ3IFFISd5q3VA9dG/view?usp=sharing" target="_blank">
        <img width="567" height="300"
             src="https://github.com/user-attachments/assets/7b0dfe89-659a-401a-af4d-191200edaa1d"
             title="Overview of result page showing annotated glycans">
      </a><br>
      <em>Fig a: Annotated glycans overview</em>
    </td>
    <td align="center">
      <a href="https://drive.google.com/file/d/17ZeW9VZuVAAX3NnSdsu416h4_2gG_mu0/view?usp=sharing" target="_blank">
        <img width="314" height="304"
             src="https://github.com/user-attachments/assets/d432ad71-e95f-4016-bbf5-733eb57c76f7"
             title="Overview of results page showing GOOD/BAD marking">
      </a><br>
      <em>Fig b: GOOD/BAD marking interface</em>
    </td>
  </tr>
</table>
<br>


**Step 2: Download PDF, TSV and Fill in Missing Annotations**

We will use this [annotated PDF](https://drive.google.com/file/d/1uD8PR2_ZySKSnfjTcqGG7kNzmqsKGaBE/view?usp=sharing) and its [corresponding TSV file](https://drive.google.com/file/d/1G-pZtz5dSUNeG3sXyR3GcR3BGiUyf5BT/view?usp=sharing) as an example to correct boundaries, add annotations, and update the TSV file you have downloaded. You may need to open the example PDF in a dedicated PDF reader (such as Adobe Acrobat) to view the comments and make additional annotations, including boundary corrections where necessary. The corrected PDF and TSV files are also available for reference via the following links: Corrected PDF and Corrected TSV.