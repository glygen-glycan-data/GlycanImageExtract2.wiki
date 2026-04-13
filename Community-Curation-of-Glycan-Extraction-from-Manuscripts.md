**Submit results for improvement**

Welcome. This platform enables you to contribute to the enhancement of the Glycan Image Extractor. Your curated submissions help refine our models and improve overall performance.

This tool supports the extraction and annotation of glycan images from any open-source scientific research article, as well as from any PDF document you upload. Your contributions will help lay the foundation for our long-term vision of creating a unified, accessible repository of glycan images.
This page includes **helpful hyperlinks**, **example images** and **step-by-step instructions** that will guide you through the process. You can also refer to the **FAQs** at the end for any questions you may have.
 
By following the three simple steps outlined below, you can contribute to our growing, community-curated repository of manually annotated glycan images. These annotations serve as the gold-standard training data for our YOLO model and play a crucial role in improving the accuracy and performance of Glycan Image Extractor.

**Step 1: Manually Review and Validate Annotated Glycans**
1. Once you click on your annotated PDF (**your result**), you will be redirected to a page displaying all the figures from the document, along with the corresponding extracted glycans, each presented and annotated individually (as shown below).

<a href="https://drive.google.com/file/d/17LLXtJCXW278B6TpQ3IFFISd5q3VA9dG/view?usp=sharing" target ="_blank"> <img width="567" height="300" alt="image" src="https://github.com/user-attachments/assets/7b0dfe89-659a-401a-af4d-191200edaa1d" title = "Overview of result page showing annotated glycans"/>  </a>
<br>

2. For each annotation, you can now mark GOOD/BAD as shown below. This makes **annotating the TSV file easier**, as it eliminates the need to switch back and forth between the PDF and the TSV file. For all correct annotations as shown here, you can mark **GOOD** by clicking on the **green arrow** next to the corresponding image. This will result in the annotated pdf having green rectangles around correctly annotated images and red rectangles around incorrectly annotated images. 
<p align = "center">
<a href="https://drive.google.com/file/d/17ZeW9VZuVAAX3NnSdsu416h4_2gG_mu0/view?usp=sharing" target="_blank"> <img width="314" height="304" alt="image" src="https://github.com/user-attachments/assets/d432ad71-e95f-4016-bbf5-733eb57c76f7" title="Overview of results page showing GOOD/BAD marking" /> </a> </p>
<br>

Here are a few more examples to show you GOOD glycan annotations, so that you can mark them correctly. 


| Image | Description |
|-------|-------------|
| <a href="https://drive.google.com/file/d/1EUXuW5VY_uPc1J-s9FvYgDrZxK5oP50E/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/f5f999c5-ed36-4a6e-81eb-863e24922e6b" width="1000" title="Example of a GOOD annotation"> </a> | <div style="max-width:100px;">The additional branch containing four monosaccharides represents a separate glycan located very close to the main glycan and is correctly excluded in the extracted structure. This is evident because there are **no visible linkages connecting** the two structures. Thus, this is a **GOOD** annotation.</div> |
| <a href="https://drive.google.com/file/d/1Dh-d9tAYbVUs1Lqwp7rpq_w-0Hrz4fvf/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/06e0cd9a-11c2-4d2d-8451-442827590828" width="1000" title="Example of GOOD annotations"> </a> |<div style="max-width:100px;"> These structures are additional examples containing **only the main** glycan structure. Any additional accessory structure displayed alongside the main structure is **excluded**, including the images in the area **above the curly brackets**. Thus, this is a **GOOD annotation**. </div> |
<br> 

<i>As a summary, a few things to keep in mind while marking annotated images as <b>GOOD</b> are:</i>  

- The glycan annotation must include <b>only the main glycan structure</b> – any additional accessory structures are to be excluded to make it a <b>GOOD</b> annotation. 
 
- All the types of monosaccharides are to be represented as is. This means that blue squares (N-acetylglucoamine), green circles (Mannose), yellow circles (Galactose), purple diamonds (Sialic acid) and red triangles (Fucose) are to be <b>represented exactly</b> as is in the annotated image. You will find examples of misrepresentation in Step 1.3 which will make it a <b>BAD</b> annotation.  
 
- <b>All</b> the monosaccharides should be present to make a <b>GOOD</b> annotation. Even a single missing monosaccharide makes it a <b>BAD</b> annotation.  

For any incorrect annotations such as missing a few monosaccharides or a branch of a glycan, or any incorrect representation, you can mark BAD by clicking on the red arrow next to the corresponding image. You can do this multiple times, which will be marked as -2, -3 respectively in the TSV file making it easier to differentiate between different types of BAD annotations. Below are a few examples for badly annotated glycans. 

| Image | Description |
|-------|-------------|
| <a href="https://drive.google.com/file/d/11-PKx1CK8SJI-DG8D6G8QY60z8fXlNkZ/view?usp=sharing" target = "_blank"> <img src="https://github.com/user-attachments/assets/0266f836-46a2-4db3-aeb1-2442c7297fa4" width="1000" title="Example of BAD annotations"> </a> | <div style="max-width:100px;">These glycan structures, even though identified correctly are not extracted as such. They are dis-figured and only contain the **number of each type of monosaccharide present**. Thus, this is a **BAD** annotation.</div> |
| <a href="https://drive.google.com/file/d/1WhTXSN2W7vQEOqYyUJ4ib-AQ13CpLU6y/view?usp=sharing" target ="_blank"> <img src="https://github.com/user-attachments/assets/4a0c2e88-09cf-41e8-8297-fcc932e66e03" width="1000" title="Example of a BAD annotation"> </a> |<div style="max-width:100px;"> This glycan has a **missing blue square (N-acetylglucosamine)** in the middle of the extracted structure on the right. Thus, this is a **BAD** annotation. </div> |
| <a href="https://drive.google.com/file/d/1Q8ZcjPBYdYwgEywMVUxRmlWCJuSNyLmN/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/e6765ecf-1d4c-4493-88e7-b7b99de93269" width="1000" title="Example of a BAD annotation"> </a> | <div style="max-width:100px;"> This glycan has an **extra green circle (Mannose)** mistakenly taken from the area above the curly bracket, on the leftmost branch of the extracted structure. Thus, this is a **BAD** annotation. </div> |
| <a href="https://drive.google.com/file/d/1Hihw4tHzb845sVD1Fw4MD1bAcP45djk2/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/ab6f1c9a-577b-4764-a55b-a71da39117d2"  width="1000" title="Example of BAD annotations"> </a> | <div style="max-width:100px;"> These glycan structures have a **misrepresented blue square (GlcNAc)** – they are annotated as blue circles (Glucose) on the right. Thus, these are **BAD** annotations. </div> |
| <a href="https://drive.google.com/file/d/1nysr2U7w2FpsB8ewzRB2JFS0686EXtfN/view?usp=sharing" target="_blank"> <img src="https://github.com/user-attachments/assets/89c80300-103f-4c53-9504-80be9a236b3a" width="1000" title="Example of a BAD annotation"> </a> | <div style="max-width:100px;"> This glycan has the **leftmost branch missing** on the extracted structure. Thus, this is a **BAD** annotation. </div> |
<br> 

In short, any annotated image that is incomplete, misrepresented or have extra monosaccharides are to be marked BAD.

**Step 2: Download PDF, TSV and Fill in Missing Annotations**

We will use this [annotated PDF](https://drive.google.com/file/d/1uD8PR2_ZySKSnfjTcqGG7kNzmqsKGaBE/view?usp=sharing) and its [corresponding TSV file](https://drive.google.com/file/d/1G-pZtz5dSUNeG3sXyR3GcR3BGiUyf5BT/view?usp=sharing) as an example to correct boundaries, add annotations, and update the TSV file you have downloaded. You may need to open the example PDF in a dedicated PDF reader (such as Adobe Acrobat) to view the comments and make additional annotations, including boundary corrections where necessary. The corrected PDF and TSV files are also available for reference via the following links: Corrected PDF and Corrected TSV.