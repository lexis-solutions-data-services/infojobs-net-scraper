## 📓 InfoJobs Scraper

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.10` |
| **Last Update** | Dec 1, 2025 |

---



![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/infojobs.png)


## 💻 Integration Examples

This repository includes example code showing how to integrate the `infojobs-net-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---


## What does InfoJobs Scraper do?

InfoJobs Scraper is a tool that allows you to extract job postings data from [InfoJobs.net](www.infojobs.net/) quickly and easily. It extracts data such as:

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/wbf0Fhax2HIoTywGc/5Ggxm2fLDJNMNIzIR-3bb2117b8ccbc0a4c8eaa74423130616_icon.png" alt="InfoJobs.net Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/infojobs-net-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


- Company name
- Job title
- Location
- Salary
- Contract type
- Job description

## How can you use the InfoJobs data?

The InfoJobs data you can extract with this scraper can be used for a variety of purposes, such as:

- **Job market analysis**: Analyze trends in job postings, such as the most in-demand skills or the average salary for specific positions.
- **Competitive intelligence**: Monitor job postings by competitors to gain insights into their hiring practices and strategies.
- **Research**: Use the data for academic or industry research on employment trends, skills demand, or labor market dynamics.
- **Career planning**: Identify opportunities for reskilling or upskilling based on in-demand positions and required qualifications.
- **Data visualization**: Create maps or graphs showing job distribution across regions or sectors, helping to identify hotspots of opportunity or under-employment.

## How to scrape InfoJobs

It is super easy to scrape [InfoJobs.net](www.infojobs.net/) with InfoJobs Scraper. Just follow these few steps and you will get your data in a few minutes.

1.  Click on **Try for free**.
2.  Enter the search URL with filter options or location for your search.
3.  Click on **Save & Start**.
4.  When the scraper has finished, you can preview and download your data from the Output tab.

## Example of InfoJobs Scraper input

```json
{
  "query": "react",
  "location": "barcelona",
  "maxItems": 10
}
```

## Example of InfoJobs Scraper output

```json
{
  "id": "e4687ccf8745739ac6c60eea4a8f1e",
  "companyName": "Eurofirms People First",
  "companyLogo": "https://multimedia.infojobs.net/api/v1/tenants/c7e2b9c1-8480-43b0-ad9e-000c17aa2cbb/domains/718302b6-5343-43d3-a8a3-829dc3da0893/buckets/6f3ab1cc-5920-4f4e-b131-46a4587a0e1f/images/c7/c7753c49-b5a5-4de5-9de1-00349c6b7430?jwt=eyJhbGciOiJSUzI1NiJ9.eyJpYXQiOjE2ODIwNzIzODEsInJxcyI6IkdFVFxcL3RlbmFudHMvYzdlMmI5YzEtODQ4MC00M2IwLWFkOWUtMDAwYzE3YWEyY2JiL2RvbWFpbnMvNzE4MzAyYjYtNTM0My00M2QzLWE4YTMtODI5ZGMzZGEwODkzL2J1Y2tldHMvNmYzYWIxY2MtNTkyMC00ZjRlLWIxMzEtNDZhNDU4N2EwZTFmL2ltYWdlcy9jNy9jNzc1M2M0OS1iNWE1LTRkZTUtOWRlMS0wMDM0OWM2Yjc0MzAiLCJtZXRhZGF0YSI6eyJydWxlIjp7InZlcnNpb24iOiIyMDE2LTEwIiwiYWN0aW9ucyI6W119fX0.DDGqN4XRIG2zvGb_o9W0gywmyAmzHymuakwIp6WDFns6B1B2yCcvu4TDuoVTePpSAkUIWJ-fZbmHLKI8a-iwLAG5nE0KK6TS2a9_4pZJaBJwZYTSfDrr4RPYyBUasXcrAVxYvcKZWsLwXHN__y0W4zdoclH0G4I2jULx95qtGAXgx3NHTP0Kr0mJomm9_xYGcNrSvwLnzag45lPVXls-4tBmjHqFp9y7q3Dgh_r98MaS2UbVvxswgcGciFuMCIorHHbMRyHoXx4STYNGQsbuzwA3Iq36e3LTJ2TMi54kiN1HLOIqarZPez_fFHBhxCHeU0uuKrByMxq9zyhr9A4_Pw&AccessKeyId=d724d9a53d95a810",
  "companyLink": "https://eurofirms-peoplefirst.ofertas-trabajo.infojobs.net",
  "title": "Instalador/a",
  "descriptionText": "Desde Eurofirms estamos buscando un/a técnico/a instalador/a de mantenimiento electrónico en alarmas para empresa situada en Cornellà.",
  "url": "https://www.infojobs.net/cornella-de-llobregat/instalador/of-ie4687ccf8745739ac6c60eea4a8f1e?applicationOrigin=search-new&page=1&sortBy=PUBLICATION_DATE",
  "datePosted": "2024-08-23T12:20:24Z",
  "employmentType": "Contrato indefinido",
  "jobLocationType": "Presencial",
  "jobLocation": "Cornellà de Llobregat"
}
```

## How much will scraping InfoJobs cost you?

When it comes to scraping, it can be challenging to estimate the resources needed to extract data, as use cases may vary significantly. That's why the best course of action is to **run a test scrape** with a small sample of URLs. You’ll get your price per scrape, which you’ll then multiply by the number of scrapes you intend to do.

Check out the video below for a few helpful tips. And don't forget that choosing a higher plan will save you money in the long run.

[How much does web scraping with Apify cost?](https://www.youtube.com/watch?v=-wyz2iscZ30 'How much does web scraping with Apify cost?')

## Want to scrape other job boards in Europe?

You can use the other dedicated Job Scrapers if you want to scrape specific job posting websites. Each of them is built particularly for the corresponding website, ensuring fast and efficient data extraction. Check them out:

<table>
<tr>
<td>🇬🇧 <a href="https://apify.com/lexis-solutions/reed-co-uk-scraper">Reed.co.uk Scraper</a></td>
<td>🇬🇧 <a href="https://apify.com/lexis-solutions/totaljobs-scraper">TotalJobs Scraper<a></td>
<td>🇩🇪 <a href="https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper">Arbeitsagentur Scraper</a></td>
</tr>
<tr>
<td>🇫🇷 <a href="https://apify.com/lexis-solutions/hellowork-scraper">HelloWork Scraper</a></td>
<td>🇳🇱 <a href="https://apify.com/lexis-solutions/werk-nl-scraper">Werk.nl Scraper</a></td>
<td>
💡 <a href="mailto:scraping@lexis.solutions"> Request a custom job board scraper</a> 
</td>
</tr>
</table>

## Not doing what you need?

InfoJobs scraper doesn’t exactly do what you need? We can help you with that. Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

## Integrations and InfoJobs Scraper

Last but not least, InfoJobs Scraper can be connected with almost any cloud service or web app thanks to [integrations on the Apify platform](https://apify.com/integrations). You can integrate with Make, Zapier, Slack, Airbyte, GitHub, Google Sheets, Google Drive, LangChain, [and more](https://docs.apify.com/integrations).

You can also use [webhooks](https://docs.apify.com/integrations/webhooks) to carry out an action whenever an event occurs, e.g. get a notification whenever InfoJobs Scraper successfully finishes a run.

## Using InfoJobs Scraper with the Apify API

The Apify API gives you programmatic access to the Apify platform. The API is organized around RESTful HTTP endpoints that enable you to manage, schedule, and run Apify projects. The API also lets you access any datasets, monitor actor performance, fetch results, create and update versions, and more.

To access the API using Node.js, use the apify-client NPM package. To access the API using Python, use the Apify client PyPI package.

Check out the [Apify API reference](https://docs.apify.com/api/v2) docs for full details or click on the [API tab](https://apify.com/streamily/infojobs-scraper/api) for code examples.

## Is it legal to scrape job data from InfoJobs?

Our [Jobs Scrapers](https://apify.com/store?category=jobs) are ethical and **do not extract any personal data**. They only extract information that the user has chosen to share publicly. However, you should be aware that your results could contain personal data. You should not scrape personal data unless you have a legitimate reason to do so.

If you’re unsure whether your reason is legitimate, consult your lawyers. You can also read our blog post on the [legality of web scraping](https://blog.apify.com/is-web-scraping-legal/) and [ethical scraping](https://blog.apify.com/what-is-ethical-web-scraping-and-how-do-you-do-it/).

## Need to scrape other job data?

- UK 🇬🇧

  - [TotalJobs Scraper](https://apify.com/lexis-solutions/totaljobs-scraper)

- France 🇫🇷

  - [HelloWork Scraper](https://apify.com/lexis-solutions/hellowork-scraper)

- Germany 🇩🇪

  - [Arbeitsagentur Scraper](https://apify.com/lexis-solutions/bundesagentur-fur-arbeit-arbeitsagentur-scraper)

- Netherlands 🇳🇱

  - [Werk.nl Scraper](https://apify.com/lexis-solutions/werk-nl-scraper)

- Sweden 🇸🇪

  - [Arbetsformedlingen Scraper](https://apify.com/lexis-solutions/arbetsformedlingen-se-scraper)

## Your feedback

We’re always working on improving the performance of our Actors. So if you’ve got any technical feedback on InfoJobs Scraper or simply found a bug, please create an issue on the Actor’s [Issues tab](https://console.apify.com/actors/wbf0Fhax2HIoTywGc/issues) in Apify Console.
