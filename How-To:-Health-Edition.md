

### Health Collections
1. Extend hardware inventory.
2. Import Client Health collections.
3. Import Security Health collections (this will fail to import if the hardware inventory isn't extended).
4. Give collections time to refresh (up to 24 hours).
5. Remediate issues.

### Active Directory Group Policy Auditing
1. Run MigrateGPOBaselinesToDCM.ps1 to convert existing GPO objects to SCCM DCM.
2. Deploy DCM to client.
3. Audit and remediate.