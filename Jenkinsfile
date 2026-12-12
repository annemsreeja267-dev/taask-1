pipeline {
  agent none

  environment {
    AMD64_RESULT = 'NOT RUN'
    ARM64_RESULT = 'NOT RUN'
    AMD64_ARCH = 'N/A'
    ARM64_ARCH = 'N/A'
  }

  stages {
    stage('Linux amd64') {
      agent { label 'linux && amd64' }
      steps {
        script {
          try {
            env.AMD64_ARCH = sh(script: 'uname -m', returnStdout: true).trim()
            if (env.AMD64_ARCH != 'x86_64') {
              error("Expected x86_64 on linux-amd64; got ${env.AMD64_ARCH}")
            }
            sh 'java -version'
            env.AMD64_RESULT = 'SUCCESS'
          } catch (err) {
            env.AMD64_RESULT = 'FAILURE'
            currentBuild.result = 'UNSTABLE'
            echo "amd64 stage failed: ${err}"
          }
        }
      }
    }

    stage('Linux arm64') {
      agent { label 'linux && arm64' }
      steps {
        script {
          try {
            env.ARM64_ARCH = sh(script: 'uname -m', returnStdout: true).trim()
            if (env.ARM64_ARCH != 'aarch64' && env.ARM64_ARCH != 'arm64') {
              error("Expected ARM64 on linux-arm64; got ${env.ARM64_ARCH}")
            }
            sh 'java -version'
            env.ARM64_RESULT = 'SUCCESS'
          } catch (err) {
            env.ARM64_RESULT = 'FAILURE'
            currentBuild.result = 'UNSTABLE'
            echo "arm64 stage failed: ${err}"
          }
        }
      }
    }

    stage('Create and archive report') {
      agent { label 'linux && amd64' }
      steps {
        script {
          def report = """<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Jenkins build report #${env.BUILD_NUMBER}</title>
  <style>
    body { font: 16px/1.6 system-ui, sans-serif; max-width: 850px; margin: 40px auto; padding: 0 20px; color: #17202c; }
    h1 { color: #9b1c25; } table { width: 100%; border-collapse: collapse; margin: 20px 0; }
    th, td { padding: 12px; border: 1px solid #d7dee7; text-align: left; }
    th { background: #f3f5f8; } .ok { color: #147d45; font-weight: 700; } .bad { color: #b42318; font-weight: 700; }
  </style>
</head>
<body>
  <h1>Jenkins Remoting Build Report</h1>
  <p>Build #${env.BUILD_NUMBER} · ${env.BUILD_ID}</p>
  <table>
    <thead><tr><th>Agent</th><th>Architecture detected</th><th>Result</th></tr></thead>
    <tbody>
      <tr><td>linux-amd64</td><td>${env.AMD64_ARCH}</td><td>${env.AMD64_RESULT}</td></tr>
      <tr><td>linux-arm64</td><td>${env.ARM64_ARCH}</td><td>${env.ARM64_RESULT}</td></tr>
    </tbody>
  </table>
  <p>Overall Jenkins result: ${currentBuild.currentResult}</p>
</body>
</html>
"""
          sh 'mkdir -p reports'
          writeFile file: 'reports/build-report.html', text: report
        }
        archiveArtifacts artifacts: 'reports/build-report.html', fingerprint: true
      }
    }
  }
}
