# Background
* There are multiple versions of the VRDR IG​
  * VRDR STU2.2 (current) vrdr-dotnet 4.1.8 ​
  * VRDR STU3.0 (future) vrdr-dotnet 5.0.x​
* These IG versions are not compatible in either direction​
  * A VRDR STU2.2 record is not compliant with VRDR STU3.0​
  * A VRDR STU3.0 record is not compliant with VRDR STU2.2​
* Jurisdictions will not update all at once so we will need to support STU2.2 and STU3.0 at the same time​
  * Any given jurisdiction will need to support one version at a time​
  * NCHS and STEVE will need to support all versions