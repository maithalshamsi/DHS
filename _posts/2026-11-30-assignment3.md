---
title: "Mapping the 1930 Newcastle Telephone Directory Using LLMs"
tags:
  - static sites
  - Markdown
  - Interactive Map
  - R
  - F26
---

Historical sources have valuable information and data that can be difficult to analyze in their original form. For this assignment, we chose the 1930 *Newcastle District Telephone Directory*. Our overall goal was to transform the historical information into a structured spatial dataset and visualize it through an interactive map. In order to achieve this, we decided to independently use two large language models (LLMs), ChatGPT and Gemini, to extract and organize information from the same source. Throughout this process, we explored the effectiveness of LLMs in historical data extraction, as well as the importance of prompt engineering. We also got to question how human decisions influence the creation, interpretation, and reliability of spatial information. 

A telephone directory is a printed record containing information about telephone subscribers. This includes individuals, organizations, and businesses. We decided to select the Newcastle telephone directory because it contains a variety of historical information, particularly geographical information that can be used for spatial analysis. 

In 1930, Newcastle was an Australian industrial city shaped by its coal mining and steel industries (Blackshaw, 2016). Mapping historical telephone directories could help us better understand the city's social and economic structure during the period. By examining the spatial distribution of individuals, businesses, and organizations, it could offer insights on economic activity based on the relationship between residential and commercial areas.

To begin, we selected pages 42 and 43 because they provided a number of entries, including many bold ones that suggest the pages include businesses and organizations as well while remaining manageable for comparison and verification. We were particularly surprised by the amount of personal information available, including names, jobs, locations, and phone numbers. However, this also raised some ethical concerns when it comes to privacy, as these are publicly available and by transforming it to an interactive map, it makes personal information easily accessible. In addition, it is important to note that the directory only represents listed telephone subscribers rather than the whole population of Newcastle.

**Figure 1**  
*Pages 42 and 43 of the original directory.*

<img src="/DHS/assets/images/a3_figure1.png"
     style="width:500px; max-width:100%; height:auto; margin:auto; display:block;" />

Before extracting information from the directory, we needed to determine how our data set should be structured. We used ChatGPT to assist us in designing an appropriate data model. Based on the suggestions and the information available in our source, We initially selected 14 columns. These include the ID, name, entry type, occupation, street number, street name, suburb, telephone exchange, telephone number, page, full address, latitude, longitude and notes. However, this structure was later adjusted during geocoding, resulting in a final data set containing 15 columns, including a location column to specify the area of each entry.

While some information such as names, occupations and numbers were directly available in the directory, some other information required interpretation. For example, classifying entries such as individuals, businesses, or organizations required understanding the context of each listing that the LLM was able to interpret. Also, since geographical coordinates were not available in the original source, they needed to be obtained later through Nominatim. This connects to Gregory et al. (2018, p. 145), which explores the transformation of spatial information within historical text in forms suitable for geographical analysis like containing place names and coordinates derived from the text or gazetteer. 

We also used ChatGPT to assist us in developing our initial extraction prompt. However, we fixed the prompt by making our instructions more specific and strict. We instructed the LLMs not to invent missing information or to remove any incomplete entries or alter original abbreviations. For example, missing information was to remain blank and uncertain information was to be flagged. This process showed us that data modelling is not entirely neutral, as our decisions determined what information was extracted, how it was categorized and how it could be analyzed.


**Figure 2**  
*Final extraction prompt used to transform historical telephone directory entries into a structured dataset.*

```text
I am working with a historical telephone directory from Newcastle, Australia, published in November 1930.Extract all the entries from the attached screenshot and organize them into a structured table using the following columns:id, name, entry_type, occupation, street_number, street_name, suburb, telephone_exchange, telephone_number, page, full_address, latitude, longitude, notes Follow these rules:
	•	Each distinct listing should have its own row.
	•	Do not invent missing information.
	•	Leave missing information blank.
	•	Preserve the original spelling and telephone exchange abbreviations.
	•	Flag any unclear or unreadable information.
	•	Classify each entry as an individual, business or organization when possible.
	•	Do not assume the suburb based on the telephone exchange.
	•	Leave full_address, latitude and longitude empty for now.
	•	The original page number is 42.
At the end, tell me how many entries you extracted and explain any difficulties you encountered.
```

To explore the effectiveness of different LLMs in historical data extraction, we decided to independently use two different ones. We used ChatGPT and Gemini to process the same pages using the same parsing prompt to ensure consistent outputs in terms of the structure. This then helped with comparing our spreadsheet to identify similarities, differences, and potential inconsistencies before combining our results into one final data set.

We noticed that Gemini extracted 311 entries, while the ChatGPT dataset contained 312. Although both datasets followed a similar structure and the same exact prompt, noticeable differences appeared in the classification of entries. Gemini categorized 230 entries as individuals, 69 as businesses and 12 as organizations. In comparison, the ChatGPT dataset contained 220 individuals, 76 businesses and 16 organizations. This connects to Stewart and Sinha (2025, p. 5), in Retrieving Information from Unstructured Historical Sources Using Large Language Models, where they talk specifically about the effectiveness of GPT and Gemini and the challenges of prompt portability as “a prompt optimized for GPT-4o will not necessarily yield promising results with Gemini 2.5 Pro.” These differences demonstrate how classifications can vary during AI assisted data extraction depending on the model.  

Therefore, after skimming through both datasets with the assistance of ChatGPT, we decided to stick with the ChatGPT dataset as a starting point and foundation before cleaning and geocoding, as it looked like it had more complete information and since the parsing prompt was generated by ChatGPT itself. It also used GPT-6.2 which may be a stronger model in terms of accuracy and deep reasoning versus Gemini’s 4 Hydrogen.

Another observation we had was the presence of missing information. Both datasets contained 195 entries without a specific suburb. Gemini also had 177 entries without an occupation, compared to 180 in our final dataset. Rather than filling these gaps with potentially inaccurate information, we prioritized preserving missing values and marking them as NA to make it clear that the data is missing rather than unintentionally leaving it blank, following the “No Empty Cells” principle in Broman and Woo’s (2018) Data Organization in Spreadsheets paper.

After selecting ChatGPT’s dataset as a starting point, data cleaning and manual verification still needed to be done as we recognized that there might be some inaccuracies. Since the size of the dataset was large and instead of manually reviewing every entry, we prompted ChatGPT to compare the two CSV files from the two LLMs and identify any discrepancies between them. There were many found, including street names, street numbers, and telephone numbers, which resulted in 11 corrections. For example, with the entry of Howes Boot Store, ChatGPT read the street number as 136 and Gemini as 126 when it was actually 136 in the original directory after checking **(see Table 1)**. This highlights the limitations of optical character recognition (OCR) especially since the source we looked at was a historical scanned raster image, making the resolution low and causing misinterpretations with similar-looking characters and numbers. Moreover, there was a trade-off in the end: although AI saved us time with data extraction, it reduced our familiarity with the original data, which makes manual verification much harder. That is why we decided to utilize AI in the data cleaning process instead—assuming that the other entries were correct since both LLMs got the same results—and focus on the discrepancies. 

**Table 1**  
*Examples of Extraction Discrepancies Between the Two LLMs*

<img src="/DHS/assets/images/a3_table1.png"
     style="width:500px; max-width:100%; height:auto; margin:auto; display:block;" />

When it came time to geocode, we first anonymized all the individuals by replacing their names with the identifier “Individual [Number].” This tackled the ethical concern regarding privacy, as it makes information less accessible with identities hidden. Initially, we used an AI-generated Google Apps Script to geocode the addresses; however, that resulted in only 99 geocoded entries that we were not even sure if they were reliable, especially with the source of the script. Thus, we opted to use the R Notebook provided in class instead that used Nominatim to successfully geocode 246 entries. 

After geocoding, we created the map to visually examine the spatial distribution of the points to determine the accuracy of the geocoding results. This made us discover one outlier geocoded in Sydney, when the directory is for Newcastle, so we manually removed the entry’s coordinates because we felt it was better to leave it unmapped than represent it in a potentially inaccurate location. Additionally, after we manually verified the discrepancies, we had to re-geocode the entries, which resulted in an addition of two mappable entries. This demonstrates how the accuracy of extraction optical character recognition (OCR) can affect the geocoding coverage. In total, 265 of 312 (84.9%) entries from the two pages had mappable coordinates.  

To create the map with layers, we used the R notebook from the previous assignment to be able to visualize the geographical distribution of the Newcastle telephone directory. The entry_type column from the dataset is what was used to divide the map into three layers: individuals represented in turquoise, businesses represented in pink, and organizations represented in purple. By using these distinct colors we are able to easily distinguish the concentrations of each area across Newcastle. Additionally, if we were to study the phone book, the layers can be utilized by toggling them on and off to examine the spatial distribution of each category independently or simultaneously compare them with one another.

<div style="width:100%; height:70vh;">
  <iframe
    src="https://mmeeraa.github.io/DHS/assets/maps/newcastle_1930_finalmap.html"
    style="width:100%; height:100%; border:none;">
  </iframe>
</div>

The overall concentration of the map showcases most of the entries in central and eastern Newcastle. Specifically, individuals constituted the majority of the points while businesses and organizations were very few. The difference in representation does not necessarily showcase the reality as it could be influenced by the purpose of the telephone directory where it is mostly individuals but it also could potentially be coverage bias as not everyone would have access or perhaps afford telephone services in 1930. There is also the possibility of a fee for commercial listings which could explain the difference in representation for businesses and organizations. Therefore, the patterns and plotted points we observed in the map reflect the way the data was collected and represented in the directory rather than the reality of Newcastle.

**Figure 3**  
*Spatial Distribution and Representation of Individuals, Businesses, and Organizations*

<img src="/DHS/assets/images/a3_figure3.png"
     style="width:500px; max-width:100%; height:auto; margin:auto; display:block;" />

Throughout the entire process of prompt design, LLM data extraction, cleaning, and geocoding, we came across several limitations. Although the utilization of an LLM to extract data from a document with several entries was much more time efficient, optical character recognition (OCR) with AI has its limits with accuracy especially when dealing with historical pixelated images. In addition, we compared the two LLM outputs to identify discrepancies as our form of cleaning which might not be the most complete method since similar results were not verified. We treated the agreement between the two LLMs as an indication that the data is accurate instead. As for geocoding, although the R notebook produced more geocoded entries than the AI generated Google Apps Script, it does not mean that it was more accurate. Since the directory is from 1930, a lot of the streets and addresses may not exist anymore. Unless we verify with other historical sources, it is difficult to determine accurate geographical coordinates of the places.

Therefore, the final dataset and map of the Newcastle telephone directory from 1930 is not a neutral or accurate representation. The coverage of the telephone directory itself and our decisions is what influenced what was represented on the map when it came to selecting just the two pages, the features, categorizing them, and reflecting with three layers on the map.

Overall, we were able to transform the scanned documents from the 1930 Newcastle telephone directory into a structured dataset and further into an interactive digital map through the use of LLM extractions and Nominatim geocoding. The use of LLMs made the extraction process much faster but also helped with interpreting information from broader contextual knowledge and outside sources that the model has access to that we researchers, unfamiliar with Newcastle, may have lacked. Despite that, human verification and critical thinking is still essential throughout the process to ensure accuracy and context is maintained. Ultimately, these new computational methods are valuable as they provide a way to process large amounts of information and in addition provide a new way of visualizing historical data other than its original text form like through mapping.



**References**

1930 Newcastle District Telephone Directory - University of Newcastle RBCOLL 919.4420025 NEWS. (1930). https://archive.org/details/nswtelephonedirectorynewcastlehuntervalleydistrictsnovember1930.rbcoll919.4420025news

Blackshaw, A. (2016, March 14). Newcastle time capsule. National Film and Sound Archive. NFSA. https://www.nfsa.gov.au/stories/articles/newcastle-time-capsule

Broman, K. W., & Woo, K. H. (2018). Data Organization in Spreadsheets. The American Statistician, 72(1), 2–10. https://doi.org/10.1080/00031305.2017.1375989

Gregory, I., Donaldson, C., Hardie, A., & Rayson, P. (2018). Modeling space in historical texts. The Shape of Data in the Digital Humanities, 1, 133–149. https://doi.org/10.4324/9781315552941-5

Stewart, S. D., & Sinha, S. (2025). Retrieving information from unstructured historical sources using large language models. Computational Humanities Research, 1, Article e17. https://doi.org/10.1017/chr.2025.10019


**READY FOR GRADING**
