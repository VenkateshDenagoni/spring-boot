pipeline {
  agent any

  environment {
    MVN = 'mvn'   // change to 'mvnw.cmd' if you add maven wrapper
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }

    stage('Build') {
      steps {
        bat "%MVN% -B -DskipTests clean package"
      }
      post {
        always {
          archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        }
      }
    }

    stage('Run app and exercise retry') {
      steps {
        powershell '''
          $jar = Get-ChildItem -Path target -Filter *.jar | Select-Object -First 1
          if (-not $jar) { Write-Error "Jar not found"; exit 1 }

          # Start app
          $proc = Start-Process -FilePath "java" -ArgumentList "-jar","$($jar.FullName)" -PassThru

          # Wait for health
          $ok = $false
          for ($i=0; $i -lt 40; $i++) {
            try {
              $r = Invoke-WebRequest -Uri http://localhost:8081/actuator/health -UseBasicParsing -TimeoutSec 3
              if ($r.StatusCode -eq 200) { $ok = $true; break }
            } catch {}
            Start-Sleep -Seconds 1
          }
          if (-not $ok) {
            Write-Error "App didn't start"
            $proc | Stop-Process -Force
            exit 1
          }

          # Call endpoints that the repo documents (these trigger retry scenarios)
          Write-Output "Calling simple-retry..."
          curl "http://localhost:8081/movies/3?retryType=simple-retry" --max-time 10

          Write-Output "Calling retry-with-fallback..."
          curl "http://localhost:8081/movies/4?retryType=retry-with-fallback" --max-time 10

          Start-Sleep -Seconds 3

          # Stop app
          $proc | Stop-Process -Force
        '''
      }
    }
  }

  post {
    always {
      echo "Pipeline finished — check console logs for Retry events."
    }
  }
}
