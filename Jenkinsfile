pipeline {
  agent any

  environment {
    SOURCE_REPOSITORY_URL = 'https://github.com/turban-sizzle/fluffy-octo-sniffle.git'
    SOURCE_BRANCH = 'main'
    PYTHON_TEST_IMAGE = 'python:3.11-slim@sha256:ae52c5bef62a6bdd42cd1e8dffef86b9cd284bde9427da79839de7a4b983e7ca'
    WATER_IMAGE = 'water:ci'
    REGISTRY_IMAGE = 'localhost:5001/water:ci'
  }

  stages {
    stage('Run tests in Python container') {
      steps {
        sh '''
          set -eu

          docker run --rm "${PYTHON_TEST_IMAGE}" bash -lc "
            set -eu
            export DEBIAN_FRONTEND=noninteractive
            apt-get update >/dev/null
            apt-get install -y --no-install-recommends git >/dev/null
            rm -rf /var/lib/apt/lists/*
            git clone --depth 1 --branch '${SOURCE_BRANCH}' '${SOURCE_REPOSITORY_URL}' /workspace
            cd /workspace
            python --version
            python -m pip install --upgrade pip
            python -m pip install -r requirements.txt
            pytest --cov . --cov-report xml
          "
        '''
      }
    }

    stage('Build Water image') {
      steps {
        sh '''
          set -eu

          rm -rf water-source
          git clone --depth 1 --branch "${SOURCE_BRANCH}" "${SOURCE_REPOSITORY_URL}" water-source
          cp Dockerfile water-source/Dockerfile
          docker build --pull -t "${WATER_IMAGE}" water-source
        '''
      }
    }

    stage('Push Water image to local registry') {
      steps {
        sh '''
          set -eu

          docker tag "${WATER_IMAGE}" "${REGISTRY_IMAGE}"
          docker push "${REGISTRY_IMAGE}"
        '''
      }
    }
  }
}
