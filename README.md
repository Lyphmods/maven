# Dépôt Maven des mods Lyph

Dépôt **public** qui ne contient que les jars publiés des mods [Lyph](https://github.com/Lyphmods/handbook) dont d'autres mods ont besoin pour leur build : LyphCore (embarqué dans chaque mod Lyph), et les jars d'API (ex. celle de LyphSleepingBag pour LyphBackpack). Le code source reste dans les dépôts privés de chaque mod.

**On n'écrit rien ici à la main** : chaque mod y publie ses versions depuis sa CI (règle du handbook, ENGINEERING.md, 2026-12-10).

## Utiliser un jar publié
Dans le `build.gradle` (ou `settings.gradle`) d'un mod :

```groovy
repositories {
	maven {
		name = 'Lyph'
		url = 'https://raw.githubusercontent.com/Lyphmods/maven/main'
		content { includeGroupAndSubgroups('io.github.lyphmods') }
	}
}
```

Puis la dépendance, par exemple `io.github.lyphmods.core:lyph_core-fabric:<version>`. La façon d'embarquer LyphCore (jar-in-jar) est décrite dans son dépôt.

## Organisation
Disposition Maven standard : `io/github/lyphmods/<mod>/<artefact>/<version>/`, avec les `.jar`, `.pom`, `.module` et leurs sommes de contrôle, et `maven-metadata.xml` par artefact.
