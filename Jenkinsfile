// Jenkins declarative pipeline for the eko.in Eleventy (11ty) static site.
//
// Branch-based deploys:
//   develop -> staging    master -> production    other branches -> build only (no deploy)
//
// Flow: checkout -> resolve env from branch -> install deps -> build _site/ -> rsync to server.
//
// Jenkins setup required before the first run (configure once in Jenkins, not here):
//   1. A "NodeJS" tool installation named 'node-lts' (Manage Jenkins > Tools),
//      or remove the `tools` block below and provide node/npm on the agent PATH.
//   2. SSH credentials (Kind: "SSH Username with private key") whose IDs match
//      STAGING_SSH_CREDENTIAL / PROD_SSH_CREDENTIAL below, each authorized on its
//      respective web server.
//   3. A "Secret text" credential per build-time secret the site needs, e.g.
//      ga-key, ms-clarity-tag, zoho-salesiq, etc. Map each one in the Build stage.
//
// Use this as a Multibranch Pipeline job so Jenkins builds every branch and
// exposes env.BRANCH_NAME.

pipeline {
    agent any

    tools {
        nodejs 'node-lts'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    parameters {
        // Staging target (deployed from the develop branch)
        string(name: 'STAGING_HOST', defaultValue: 'staging.eko.in',            description: 'Staging web server host')
        string(name: 'STAGING_USER', defaultValue: 'deploy',                    description: 'SSH user on the staging server')
        string(name: 'STAGING_PATH', defaultValue: '/var/www/staging.eko.in/html', description: 'Serve path on the staging server')
        string(name: 'STAGING_BASE_URL', defaultValue: 'https://staging.eko.in', description: 'Public base URL for staging builds')

        // Production target (deployed from the master branch)
        string(name: 'PROD_HOST', defaultValue: 'www.eko.in',          description: 'Production web server host')
        string(name: 'PROD_USER', defaultValue: 'deploy',              description: 'SSH user on the production server')
        string(name: 'PROD_PATH', defaultValue: '/var/www/eko.in/html', description: 'Serve path on the production server')
        string(name: 'PROD_BASE_URL', defaultValue: 'https://eko.in',   description: 'Public base URL for production builds')
    }

    environment {
        // SSH credential IDs configured in Jenkins (see header notes).
        STAGING_SSH_CREDENTIAL = 'eko-website-staging-ssh'
        PROD_SSH_CREDENTIAL    = 'eko-website-prod-ssh'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Resolve environment') {
            steps {
                script {
                    // Pick the deploy target from the branch being built.
                    if (env.BRANCH_NAME == 'master') {
                        env.DEPLOY_ENV     = 'production'
                        env.DEPLOY_HOST    = params.PROD_HOST
                        env.DEPLOY_USER    = params.PROD_USER
                        env.DEPLOY_PATH    = params.PROD_PATH
                        env.BASE_URL       = params.PROD_BASE_URL
                        env.SSH_CREDENTIAL = env.PROD_SSH_CREDENTIAL
                    } else if (env.BRANCH_NAME == 'develop') {
                        env.DEPLOY_ENV     = 'staging'
                        env.DEPLOY_HOST    = params.STAGING_HOST
                        env.DEPLOY_USER    = params.STAGING_USER
                        env.DEPLOY_PATH    = params.STAGING_PATH
                        env.BASE_URL       = params.STAGING_BASE_URL
                        env.SSH_CREDENTIAL = env.STAGING_SSH_CREDENTIAL
                    } else {
                        // Feature/PR branches: build & verify only, never deploy.
                        env.DEPLOY_ENV = 'none'
                        env.BASE_URL   = params.STAGING_BASE_URL
                    }
                    echo "Branch '${env.BRANCH_NAME}' -> deploy target: ${env.DEPLOY_ENV}"
                }
            }
        }

        stage('Install dependencies') {
            steps {
                sh 'node --version && npm --version'
                // npm ci installs exactly from package-lock.json — reproducible & CI-friendly.
                sh 'npm ci'
            }
        }

        stage('Build') {
            steps {
                // Build-time secrets are pulled from Jenkins "Secret text" credentials
                // and exposed only for the duration of this step. Add/remove to match
                // the variables your build actually uses (see .env.example).
                withCredentials([
                    string(credentialsId: 'eko-ga-key',          variable: 'GA_KEY'),
                    string(credentialsId: 'eko-ms-clarity-tag',  variable: 'MS_CLARITY_TAG'),
                    string(credentialsId: 'eko-zoho-salesiq',    variable: 'ZOHO_SALESIQ'),
                    string(credentialsId: 'eko-facebook-pixel',  variable: 'FACEBOOK_PIXEL_ID')
                ]) {
                    // BASE_URL was resolved per-environment in 'Resolve environment'.
                    sh 'npm run build'
                }
            }
        }

        stage('Deploy to staging') {
            when { branch 'develop' }
            steps {
                sshagent(credentials: [env.STAGING_SSH_CREDENTIAL]) {
                    // Trailing slash on _site/ copies its contents (not the dir itself).
                    // --delete removes stale files on the server so it mirrors the build.
                    sh '''
                        rsync -az --delete \
                            -e "ssh -o StrictHostKeyChecking=accept-new" \
                            _site/ \
                            "${DEPLOY_USER}@${DEPLOY_HOST}:${DEPLOY_PATH}/"
                    '''
                }
            }
        }

        stage('Approve production deploy') {
            when { branch 'master' }
            steps {
                // Pause for a human to approve before touching production.
                // Times out (and aborts the build) if nobody responds.
                timeout(time: 30, unit: 'MINUTES') {
                    // submitterParameter captures the approver's username into APPROVED_BY.
                    script {
                        env.APPROVED_BY = input(
                            message: "Deploy ${env.GIT_COMMIT?.take(7)} to production (${env.DEPLOY_HOST})?",
                            ok: 'Deploy',
                            submitter: 'release-team',
                            submitterParameter: 'APPROVED_BY'
                        )
                    }
                    echo "Production deploy approved by: ${env.APPROVED_BY}"
                }
            }
        }

        stage('Deploy to production') {
            when { branch 'master' }
            steps {
                sshagent(credentials: [env.PROD_SSH_CREDENTIAL]) {
                    sh '''
                        rsync -az --delete \
                            -e "ssh -o StrictHostKeyChecking=accept-new" \
                            _site/ \
                            "${DEPLOY_USER}@${DEPLOY_HOST}:${DEPLOY_PATH}/"
                    '''
                }
            }
        }
    }

    post {
        success {
            script {
                if (env.DEPLOY_ENV == 'none') {
                    echo "Built ${env.GIT_COMMIT?.take(7)} on '${env.BRANCH_NAME}' (no deploy for this branch)."
                } else {
                    def approver = env.APPROVED_BY ? " — approved by ${env.APPROVED_BY}" : ''
                    echo "Deployed ${env.GIT_COMMIT?.take(7)} to ${env.DEPLOY_ENV} (${env.DEPLOY_HOST}:${env.DEPLOY_PATH})${approver}"
                }
            }
            archiveArtifacts artifacts: '_site/**', allowEmptyArchive: false, fingerprint: true
        }
        failure {
            echo 'Build or deploy failed — check the stage logs above.'
        }
        always {
            cleanWs()
        }
    }
}
