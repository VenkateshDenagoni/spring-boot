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

          # Give the application a short extra buffer to finish initialization
          Write-Output "App is healthy. Waiting 5 more seconds for full initialization..."
          Start-Sleep -Seconds 5

          # Call endpoints that the repo documents (these trigger retry scenarios)
          Write-Output "Calling simple-retry..."
          try {
            $response1 = Invoke-WebRequest -Uri "http://localhost:8081/movies/1?retryType=simple-retry" -UseBasicParsing -TimeoutSec 30
            Write-Output "Response: $($response1.StatusCode) - $($response1.Content)"
          } catch {
            Write-Output "Error calling simple-retry: $_"
          }

          Write-Output "Calling retry-with-fallback..."
          try {
            $response2 = Invoke-WebRequest -Uri "http://localhost:8081/movies/4?retryType=retry-with-fallback" -UseBasicParsing -TimeoutSec 30
            Write-Output "Response: $($response2.StatusCode) - $($response2.Content)"
          } catch {
            Write-Output "Error calling retry-with-fallback: $_"
          }

          Start-Sleep -Seconds 3

          # Stop app
          Write-Output "Stopping application..."
          $proc | Stop-Process -Force
          Write-Output "Application stopped."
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
