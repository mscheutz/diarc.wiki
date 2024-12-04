DIARC uses dotenv-java to load environment variables at runtime. To set your environment variables, create a file at

```bash
<HOME>/.diarc/.env
```

and set your environment variables in the `.env` file. 

Note that this lives outside of the git repository, so there's no danger of accidentally adding private information like API keys to the repo.

The `<HOME>/.diarc` directory is automatically added to the classpath, so any files in this directory will be available at runtime as Java resources.