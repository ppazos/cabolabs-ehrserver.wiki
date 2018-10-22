1. All servers in a cluster require a default admin/org to be able to login and generate sync tokens or cluster configs.

2. Admin users and default org should not by synced.

3. Because of 2. queries that have author=admin can't be synced, since the admin in remote with the same UID as the local admin won't exists.
  * if the query is created by and admin we can consider the admin to be the same on all the cluster and assign the remote admin as author even if it has a different UID as the local admin.
  * we can prevent admins from creating queries, since those should be created by accmans or orgmans in an account or organization, but for practical purposes we need admins to be able to create queries for any org.

4. EHRs for the default org should be synced even if the default org is not synced, this is for testing purposes.
  * Bootstrap should avoid to generate default EHRs, so the sync do not create EHRs with the same UIDs (111..., 222..., etc.) on the remote.

5. The default accman for the default org should also be unique in the cluster, since we need the accman to create the org.
  * We can set the admin user to be the accman/contact user for the default org.
  * The issue is if the accman is synced, the remote will receive a duplicated email and won't create the synced accman from the local.

6. TODO: test who OPT sync is woring
  * We need to avoid creating duplicated OPTs, since bootstrap loads base OPTs, that works for initial run , but also to reload when a prod server is rebooted.
  * Bootstrap should not load default OPTs, since those will be synced with the remote, but this can affect how prod reboot works since we need those OPTs automatically loaded in memory (will exist on the DB but cached to memory)
