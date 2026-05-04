Workflow Packages is a format of configuration that is very useful for production environments. They consist of a set of pre-compiled configurations that comprise a use case and are thus self-contained. Advantages with using Workflow Packages versus regular configuration:

*   Safe and time effective:  
    They are pre-compiled and thus immutable, making a production environment safe from manual changes to configuration. As they are already compiled, imports do not affect existing versions in the system. Rollbacks to old versions is fast and effective.
    
*   Self-contained:  
    All related configuration is contained in the package, facilitating easy transport between system and predictable contents.