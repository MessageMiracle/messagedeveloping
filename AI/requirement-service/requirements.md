# requirement-service

## project description
  to build a simple document service, human can edit it; AI can read it only;
  for every project we will have a requirements.md, it's the root rules; all code should follow it;
  and also, AI should write down all requirements to agents/llm.md, in case, we can send our requireements.md + the llm.md to another llm to implment the project

## envirnment
  we will write a simple cloudflare pages;
    bind a github account (token + account id);
    then human have a pages to edit each requirements.md of projects;
    share the raw url to AI; then AI can read it only
