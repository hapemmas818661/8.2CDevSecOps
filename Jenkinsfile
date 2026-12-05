pipeline {
    agent any
	
	triggers {
    pollSCM('* * * * *')
}

    options {
        skipDefaultCheckout()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Run Tests') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    bat 'npm test'
                }
            }
        }

        stage('Generate Coverage Report') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    bat 'npm run coverage'
                }
            }
        }

        stage('NPM Audit (Security Scan)') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    bat 'npm audit'
                }
            }
        }
		
		//Task 1 Part 2 from assignment
		stage('SonarCloud Analysis') {
			steps {
			withCredentials([string(credentialsId: 'SONAR_TOKEN', variable: 'SONAR_TOKEN')]) {
            powershell '''
                $ErrorActionPreference = 'Stop'

                if (-not (Test-Path -LiteralPath 'sonar-project.properties')) {
                    throw 'Missing sonar-project.properties in the repository root.'
                }

                $version = '8.5.0.16571'
                $package = "sonar-scanner-cli-$version-windows-x64.zip"
                $url = "https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/$package"
                $toolDir = Join-Path $env:TEMP ("sonar-cli-" + [guid]::NewGuid())
                New-Item -ItemType Directory -Path $toolDir | Out-Null

                try {
                    $zip = Join-Path $toolDir $package
                    Invoke-WebRequest -Uri $url -OutFile $zip -UseBasicParsing
                    Expand-Archive -LiteralPath $zip -DestinationPath $toolDir

                    $scanner = Get-ChildItem -Path $toolDir -Recurse -File -Filter 'sonar-scanner.bat' |
                        Select-Object -First 1

                    if (-not $scanner) {
                        throw 'sonar-scanner.bat was missing from the extracted archive.'
                    }

                    # Run from the Jenkins checkout so the scanner finds the project settings.
                    & $scanner.FullName
                    if ($LASTEXITCODE -ne 0) {
                        throw "SonarScanner exited with code $LASTEXITCODE."
                    }
                } finally {
                    Remove-Item -LiteralPath $toolDir -Recurse -Force
                }
            '''
        }
    }
}
    }
}
//Test commit 1