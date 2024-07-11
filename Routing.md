## Remix Routing

Routing is handled entirely through [Remix's routing system](https://remix.run/docs/en/main/discussion/routes) using file based routing:

<img width="366" alt="image" src="https://github.com/user-attachments/assets/5578ebc1-e056-4f0a-a9b8-fa9c7b67ed3b">

becomes:

```
/
/api
/api/event
/api/file-size
/api/logs
/browse-data/datasets
/browse-data/depositions
/competition
/data-submission-policy
/datasets/<id>
/faq
/plausible.js
/privacy
/runs/<id>
```

## Route Best Practices

- Try to make routes modular to [load data in parallel](https://remix.run/docs/en/main/discussion/routes#parallel-loading)
- Handle data fetching in route file
- Implement page as a separate component to keep route file clean