Welcome to the installation page, so nice of you to consider installing Helios.

The installation is fairly easy, it consists out of a couple of steps:
I assume you have a mysql database running with support for MyISAM tables.

1. Download this repo, either via Git or via ZIP. 
2. Create the config.json
3. Run the migrations, these will setup the database and must be ran for every update. (```yarn knex migrate:up```)
4. You can if you like run the seeds, these will setup data, keep in mind that these will destroy all your existing data. (```yarn knex seed:run```)
5. Startup the game (```yarn start```) or in dev mode (```yarn nodemon```)

That is it, good luck out there and may the fastest win!