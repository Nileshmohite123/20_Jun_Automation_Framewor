
pipeline {
    agent any

    parameters {
        choice(
            name: 'BRANCH',
            choices: ['main', 'develop'],
            description: 'Select Git branch'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['qa', 'dev', 'staging'],
            description: 'Environment to test'
        )

        choice(
            name: 'BROWSER',
            choices: ['all', 'chromium', 'firefox', 'webkit'],
            description: 'Browser to execute tests on'
        )

        choice(
            name: 'SUITE',
            choices: ['all', 'smoke', 'regression'],
            description: 'Test suite to execute'
        )
    }

    tools {
        nodejs 'NodeJS-24'
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 60, unit: 'MINUTES')
    }

    environment {
        CI = 'true'
        HEADLESS = 'true'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: "${params.BRANCH}",
                    url: 'https://github.com/Nileshmohite123/20_Jun_Automation_Framewor.git'
            }
        }

        stage('Check Node.js and npm versions') {
            steps {
                bat 'node --version'
                bat 'npm --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm ci'
            }
        }

        stage('Install Playwright Browsers') {
            steps {
                bat 'npx playwright install'
            }
        }

        stage('Run Tests') {
            steps {
                script {
                    bat 'if not exist reports\\junit-report mkdir reports\\junit-report'
                    bat 'if not exist reports\\allure-results mkdir reports\\allure-results'

                    def projectFlag = params.BROWSER == 'all'
                        ? ''
                        : "--project=${params.BROWSER}"

                    def grepFlag = ''

                    if (params.SUITE == 'smoke') {
                        grepFlag = '--grep @smoke'
                    } else if (params.SUITE == 'regression') {
                        grepFlag = '--grep @regression'
                    }

                    withEnv(["ENV=${params.ENVIRONMENT}"]) {
                        bat "npx playwright test ${projectFlag} ${grepFlag}"
                    }
                }
            }
        }
    }

    post {
        always {
            script {
                // 1. Publish JUnit results
                try {
                    junit(
                        allowEmptyResults: true,
                        testResults: 'reports/junit-report/results.xml'
                    )
                } catch (err) {
                    echo "JUnit publishing failed: ${err}"
                }

                // 2. Generate and publish Allure report
                try {
                    def allureResults = powershell(
                        script: "if (Test-Path 'reports/allure-results/*-result.json') { Write-Output 'FOUND' }",
                        returnStdout: true
                    ).trim()

                    if (allureResults) {
                        bat 'npm run allure:generate'

                        allure([
                            includeProperties: false,
                            results: [[path: 'reports/allure-results']]
                        ])
                    } else {
                        echo 'No Allure result JSON files found.'
                    }
                } catch (err) {
                    echo "Allure reporting failed: ${err}"
                }

                // 3. Publish Playwright HTML report
                try {
                    publishHTML(target: [
                        allowMissing: true,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'reports/html-report',
                        reportFiles: 'index.html',
                        reportName: 'Playwright HTML Report'
                    ])
                } catch (err) {
                    echo "HTML report publishing failed: ${err}"
                }

                // 4. Archive reports and test artifacts
                try {
                    archiveArtifacts(
                        artifacts: 'reports/**/*, test-results/**/*, logs/**/*',
                        allowEmptyArchive: true,
                        fingerprint: true
                    )
                } catch (err) {
                    echo "Artifact archiving failed: ${err}"
                }

                // 5. Email notification
                try {
                    emailext(
                        to: 'mohitenilesh7522@gmail.com',
                        mimeType: 'text/html',
                        subject: "Playwright Report - Build #${env.BUILD_NUMBER} - ${currentBuild.currentResult}",
                        body: """
<html>
<body style="font-family:Arial,sans-serif;padding:20px;color:#1e293b;">
    <h2>Playwright Automation Report</h2>

    <p><b>Build Status:</b> ${currentBuild.currentResult}</p>
    <p><b>Job:</b> ${env.JOB_NAME}</p>
    <p><b>Build Number:</b> ${env.BUILD_NUMBER}</p>
    <p><b>Branch:</b> ${params.BRANCH}</p>
    <p><b>Environment:</b> ${params.ENVIRONMENT}</p>
    <p><b>Browser:</b> ${params.BROWSER}</p>
    <p><b>Test Suite:</b> ${params.SUITE}</p>

    <h3>Test Results</h3>
    <p>Total: \${TEST_COUNTS, var="total"}</p>
    <p>Passed: \${TEST_COUNTS, var="pass"}</p>
    <p>Failed: \${TEST_COUNTS, var="fail"}</p>
    <p>Skipped: \${TEST_COUNTS, var="skip"}</p>

    <p>
        <a href="${env.BUILD_URL}">View Jenkins Build</a>
    </p>

    <p>
        <a href="${env.BUILD_URL}allure/">Open Allure Report</a>
    </p>

    <p>Playwright HTML Report is available on the Jenkins build page.</p>

    <hr/>
    <p>Automated notification from Jenkins.</p>
</body>
</html>
"""
                    )
                } catch (err) {
                    echo "Email notification failed: ${err}"
                }
            }
        }

        success {
            echo 'Playwright tests passed successfully.'
        }

        failure {
            echo 'Playwright tests failed. Check reports.'
        }

        cleanup {
            cleanWs()
        }
    }
}
