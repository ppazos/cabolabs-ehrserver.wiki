1. All servers in a cluster require a default admin/org to be able to login and generate sync tokens or cluster configs.

2. Admin users and default org should not by synced.

3. Because of 2. queries that have author=admin can't be synced, since the admin in remote with the same UID as the local admin won't exists.
  a. if the query is created by and admin we can consider the admin to be the same on all the cluster and assign the remote admin as author even if it has a different UID as the local admin.
  b. we can prevent admins from creating queries, since those should be created by accmans or orgmans in an account or organization, but for practical purposes we need admins to be able to create queries for any org.

4. EHRs for the default org should be synced even if the default org is not synced, this is for testing purposes.
  a. Bootstrap should avoid to generate default EHRs, so the sync do not create EHRs with the same UIDs (111..., 222..., etc.) on the remote.