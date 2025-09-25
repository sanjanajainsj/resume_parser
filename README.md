# LLM-powered Resume Parser 

In this project, we build a basic LLM-powered resume parser, focusing on extracting the name, email, and list of skills of the candidate from PDF or Word (.doc, .docx) files. The output of the ResumeParserLLM will be in the following JSON format:
```
{
    “name”: string,
    “email”: string,
    “skills”: List[string]
}
```

Please note, Python 3.12.11 was used for the development.
