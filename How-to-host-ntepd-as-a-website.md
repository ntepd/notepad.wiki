# Hosting ntepd on the web

1. Download the latest [release](https://github.com/ntepd/notepad/releases)
2. Make sure you have all requirements installed like Python and Python venv
3. Setup your venv via ``python3 -m venv ntepd``
4. Select your venv via ``source ntepd/bin/activate``
5. Run ``pip install -r requirements.txt``
6. Setup a PostgreSQL server (See this [guide](https://www.prisma.io/dataguide/postgresql/5-ways-to-host-postgresql))
7. Create a new file called .env and use this format: ``DATABASE_URL=(your database URI)`` (replace "(your database URI)" with your database URI.
8. Run ``python3 app.py``
9. Visit http://localhost:5000

> [!NOTE]
> You can host ntepd publicly but this is not recommended unless you are using a IP whitelist or some type of authentication.