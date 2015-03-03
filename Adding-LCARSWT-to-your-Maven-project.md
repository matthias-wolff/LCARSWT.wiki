We provide a maven repository for our LCARS Widget Toolkit so it is easy to add it to your Maven project. Just add the following code to the pom.xml in your project.

`<dependencies>`
	`<dependency>`
		`<groupId>de.tucottbus.kt.lcars</groupId>`
		`<artifactId>lcarswt</artifactId>`
		`<version>2.0.0-rc.2-SNAPSHOT</version>`
	`</dependency>`
`</dependencies>`
`<repositories>`
	`<repository>`
		`<id>LcarswtGithub</id>`
		`<url>https://raw.githubusercontent.com/matthias-wolff/LCARSWT/mvn-repo/</url>`
		`<snapshots>`
			`<enabled>true</enabled>`
			`<updatePolicy>always</updatePolicy>`
		`</snapshots>`
	`</repository>`
`</repositories>`
