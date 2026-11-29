pipeline {
    agent {
        label 'podman'
    }

    options {
        disableConcurrentBuilds()
    }

    parameters {
        booleanParam(name: 'DEBUG_LOGGING', defaultValue: false, description: 'Enable Renovate debug logging')
    }

    triggers {
        cron('H H * * *')
        GenericTrigger(
            causeString: 'Triggered by Git server webhook',
            genericVariables: [
                [key: 'GIT_REPO', regexpFilter: '', value: '$.repository.full_name'],
                [key: 'GIT_SENDER', regexpFilter: '', value: '$.sender.login']
            ],
            regexpFilterExpression: '^main (?!renovatebot$).*',
            regexpFilterText: env.BRANCH_NAME + ' $GIT_SENDER',
            silentResponse: true,
            token: '',
            tokenCredentialId: 'renovate-webhook-token'
        )
    }

    stages {
        stage('Run Renovate') {
            environment {
                LOG_LEVEL = "${params.DEBUG_LOGGING ? 'debug' : 'info'}"
            }
            steps {
                withCredentials([
                    string(credentialsId: 'renovate-github-token', variable: 'RENOVATE_GITHUB_COM_TOKEN'),
                    string(credentialsId: 'renovate-forgejo-token', variable: 'RENOVATE_TOKEN'),
                    usernamePassword(credentialsId: 'renovate-dockerhub-token', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')
                ]) {
                    sh '''
                        export RENOVATE_HOST_RULES='[{"hostType":"docker","matchHost":"docker.io","username":"'"$DOCKER_USERNAME"'","password":"'"$DOCKER_PASSWORD"'"}]'  
                        podman-remote run --rm \
                            --env LOG_LEVEL \
                            --env RENOVATE_AUTODISCOVER=true \
                            --env "RENOVATE_AUTODISCOVER_FILTER=${GIT_REPO:-lab/*}" \
                            --env RENOVATE_ENDPOINT=https://git.mikewad.com/api/v1 \
                            --env RENOVATE_GITHUB_COM_TOKEN \
                            --env RENOVATE_HOST_RULES \
                            --env 'RENOVATE_ONBOARDING_CONFIG={"extends":["local>lab/renovate-config"]}' \
                            --env RENOVATE_PLATFORM=forgejo \
                            --env RENOVATE_TOKEN \
                            --env RENOVATE_USE_CLOUD_METADATA_SERVICES=false \
                            --volume /opt/containerbase \
                            --volume renovate-cache:/tmp/renovate/cache:U,Z \
                            --volume renovate-repos:/tmp/renovate/repos:U,Z \
                            --read-only \
                            --tmpfs /tmp:noexec,nosuid \
                            --userns=nomap \
                            --security-opt no-new-privileges \
                            --cap-drop ALL \
                            --memory 2g \
                            --pids-limit 256 \
                            --cpus 1.5 \
                            docker.io/renovate/renovate:44.264.1@sha256:35777dd4aa87beee05ba64c7728a2c5e3c70687fdb654909710bac93c697efd1
                    '''
                }
            }
            post {
                cleanup {
                    cleanWs(deleteDirs: true, disableDeferredWipeout: true)
                }
            }
        }
    }

    post {
        failure {
            script {
                if (env.ALERT_EMAIL?.trim()) {
                    mail(
                        to: env.ALERT_EMAIL,
                        subject: "🚨 Build Failure - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                        body: "Build failed!\n\nJob: ${env.JOB_NAME}\nBuild: #${env.BUILD_NUMBER}\n\nCheck Jenkins logs: ${env.BUILD_URL}"
                    )
                }
            }
        }
    }
}
