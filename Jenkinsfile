pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
    timeout(time: 60, unit: 'MINUTES')
  }

  parameters {
    booleanParam(name: 'RUN_TRIVY', defaultValue: false,
                 description: 'Scan images with Trivy (needs large cached vulnerability databases)')
  }

  environment {
    REGISTRY = 'localhost:5000'
  }

  stages {
    stage('Prepare') {
      steps {
        script {
          env.IMAGE_TAG = sh(returnStdout: true, script: 'git rev-parse --short=7 HEAD').trim()
        }
        sh 'java -version && node -v && docker version --format "{{.Server.Version}}"'
      }
    }

    stage('Build & test') {
      when { not { buildingTag() } }
      parallel {
        stage('Backend') {
          steps {
            dir('services/catalog-service') {
              sh './mvnw -B verify'
            }
          }
          post {
            always {
              junit allowEmptyResults: true, testResults: 'services/catalog-service/target/surefire-reports/*.xml'
            }
          }
        }
        stage('Frontend') {
          steps {
            dir('frontend') {
              sh 'npm ci'
              sh 'npm run lint'
              sh 'npm run build'
            }
          }
        }
      }
    }

    stage('Docker build') {
      when { not { buildingTag() } }
      steps {
        retry(2) {
          sh 'docker build -t $REGISTRY/catalog-service:$IMAGE_TAG services/catalog-service'
        }
        retry(2) {
          sh 'docker build -t $REGISTRY/frontend:$IMAGE_TAG frontend'
        }
      }
    }

    stage('Trivy scan') {
      when {
        allOf {
          not { buildingTag() }
          expression { params.RUN_TRIVY }
        }
      }
      options { timeout(time: 15, unit: 'MINUTES') }
      steps {
        script {
          ['catalog-service', 'frontend'].each { img ->
            sh "docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:latest image --skip-java-db-update --no-progress --exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed ${env.REGISTRY}/${img}:${env.IMAGE_TAG}"
          }
        }
      }
    }

    stage('Push') {
      when { branch 'main' }
      steps {
        sh 'docker push $REGISTRY/catalog-service:$IMAGE_TAG'
        sh 'docker push $REGISTRY/frontend:$IMAGE_TAG'
      }
    }

    stage('Deploy dev') {
      when { branch 'main' }
      steps {
        deployTo('dev', 'shop-dev')
      }
    }

    // ---- release flow: runs only for tags such as v0.1.0 ----

    stage('Check image exists') {
      when { buildingTag() }
      steps {
        sh '''
          for img in catalog-service frontend; do
            curl -fsS http://registry:5000/v2/$img/tags/list | grep -q "\\"$IMAGE_TAG\\"" \
              || { echo "No image $img:$IMAGE_TAG in the registry. Was this commit built on main?"; exit 1; }
          done
        '''
      }
    }

    stage('Deploy staging') {
      when { buildingTag() }
      steps {
        deployTo('staging', 'shop-staging')
      }
    }

    stage('Approve production') {
      when { buildingTag() }
      steps {
        timeout(time: 30, unit: 'MINUTES') {
          input message: "Deploy ${env.TAG_NAME} (${env.IMAGE_TAG}) to production?", ok: 'Deploy to production'
        }
      }
    }

    stage('Deploy prod') {
      when { buildingTag() }
      steps {
        deployTo('prod', 'shop-prod')
      }
    }
  }

  post {
    always {
      cleanWs()
    }
  }
}

// Clones the gitops repo, then lets its deploy script do the work.
def deployTo(String envName, String namespace) {
  withCredentials([usernamePassword(credentialsId: 'gitops-pat',
                                    usernameVariable: 'GIT_USER',
                                    passwordVariable: 'GIT_TOKEN')]) {
    sh '''
      rm -rf gitops
      git clone --depth 1 "https://${GIT_USER}:${GIT_TOKEN}@github.com/${GITHUB_OWNER}/cartforge-gitops.git" gitops
    '''
    sh "cd gitops && bash scripts/deploy.sh ${envName} ${namespace} ${env.IMAGE_TAG}"
  }
}