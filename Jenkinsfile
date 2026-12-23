pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
        disableConcurrentBuilds()
    }

    triggers {
        githubPush()
        pollSCM('H/2 * * * *')
    }

    environment {
        PYTHON_EXE = 'python'
        NODE_EXE = 'node'
        NPM_EXE = 'npm.cmd'
        GIT_EXE = 'git.exe'
        FRONTEND_DIR = 'frontend'

        UAT_ROOT = 'C:\\TaskPilot-UAT'
        PROD_ROOT = 'C:\\TaskPilot-PROD'
        UAT_PORT = '5000'
        PROD_PORT = '5001'

        DB_HOST = '127.0.0.1'
        DB_PORT = '3306'
        DB_NAME = 'task_pilot'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out TaskPilot source.'
                bat '''
                    "%GIT_EXE%" rev-parse --short HEAD
                    "%GIT_EXE%" branch --show-current
                '''
            }
        }

        stage('Preflight') {
            steps {
                bat '''
                    if not exist "%WORKSPACE%\\requirements.txt" (
                        echo ERROR: requirements.txt is missing from the checkout.
                        exit /b 1
                    )
                    if not exist "%WORKSPACE%\\app.py" (
                        echo ERROR: app.py is missing from the checkout.
                        exit /b 1
                    )
                    if not exist "%WORKSPACE%\\database.py" (
                        echo ERROR: database.py is missing from the checkout.
                        exit /b 1
                    )
                    if not exist "%WORKSPACE%\\tests" (
                        echo ERROR: tests directory is missing from the checkout.
                        exit /b 1
                    )
                    if not exist "%WORKSPACE%\\%FRONTEND_DIR%\\package.json" (
                        echo ERROR: frontend\\package.json is missing from the checkout.
                        exit /b 1
                    )
                    if not exist "%WORKSPACE%\\%FRONTEND_DIR%\\package-lock.json" (
                        echo ERROR: frontend\\package-lock.json is required for npm ci.
                        exit /b 1
                    )

                    where "%PYTHON_EXE%" >nul 2>&1
                    if errorlevel 1 (
                        echo ERROR: Python was not found on the Jenkins agent PATH.
                        exit /b 1
                    )
                    "%PYTHON_EXE%" --version
                    if errorlevel 1 exit /b 1

                    where "%NODE_EXE%" >nul 2>&1
                    if errorlevel 1 (
                        echo ERROR: Node.js was not found on the Jenkins agent PATH.
                        exit /b 1
                    )
                    "%NODE_EXE%" --version
                    if errorlevel 1 exit /b 1

                    where "%NPM_EXE%" >nul 2>&1
                    if errorlevel 1 (
                        echo ERROR: npm was not found on the Jenkins agent PATH.
                        exit /b 1
                    )
                    "%NPM_EXE%" --version
                    if errorlevel 1 exit /b 1

                    where "%GIT_EXE%" >nul 2>&1
                    if errorlevel 1 (
                        echo ERROR: Git was not found on the Jenkins agent PATH.
                        exit /b 1
                    )

                    echo Preflight checks passed.
                '''
            }
        }

        stage('Backend Tests') {
            options {
                timeout(time: 30, unit: 'MINUTES')
            }
            steps {
                bat '''
                    set "VENV_DIR=%WORKSPACE%\\.venv"
                    if not exist "%VENV_DIR%\\Scripts\\python.exe" (
                        "%PYTHON_EXE%" -m venv "%VENV_DIR%"
                        if errorlevel 1 (
                            echo ERROR: Could not create the Python virtual environment.
                            exit /b 1
                        )
                    )

                    "%VENV_DIR%\\Scripts\\python.exe" -m pip install --upgrade pip setuptools wheel
                    if errorlevel 1 (
                        echo ERROR: Could not prepare pip.
                        exit /b 1
                    )

                    "%VENV_DIR%\\Scripts\\python.exe" -m pip install -r "%WORKSPACE%\\requirements.txt"
                    if errorlevel 1 (
                        echo ERROR: Backend dependency installation failed.
                        exit /b 1
                    )

                    "%VENV_DIR%\\Scripts\\python.exe" -m pip install pytest
                    if errorlevel 1 (
                        echo ERROR: pytest installation failed.
                        exit /b 1
                    )

                    "%VENV_DIR%\\Scripts\\python.exe" -m pytest "%WORKSPACE%\\tests" -v --tb=short
                    if errorlevel 1 (
                        echo ERROR: Backend tests failed.
                        exit /b 1
                    )
                '''
            }
        }

        stage('Frontend Build') {
            options {
                timeout(time: 20, unit: 'MINUTES')
            }
            steps {
                bat '''
                    cd /d "%WORKSPACE%\\%FRONTEND_DIR%"
                    call "%NPM_EXE%" ci --no-audit --no-fund
                    if errorlevel 1 (
                        echo ERROR: Frontend dependency installation failed.
                        exit /b 1
                    )

                    call "%NPM_EXE%" run build
                    if errorlevel 1 (
                        echo ERROR: Frontend production build failed.
                        exit /b 1
                    )

                    if not exist "dist\\index.html" (
                        echo ERROR: Vite did not create dist\\index.html.
                        exit /b 1
                    )
                '''
            }
        }

        stage('Package UAT Release') {
            steps {
                bat '''
                    set "RELEASE_DIR=%UAT_ROOT%\\releases\\TaskPilot-%BUILD_NUMBER%"

                    if not exist "%UAT_ROOT%\\releases" mkdir "%UAT_ROOT%\\releases"
                    if errorlevel 1 (
                        echo ERROR: Could not create the UAT releases directory.
                        exit /b 1
                    )
                    if exist "%RELEASE_DIR%" rmdir /S /Q "%RELEASE_DIR%"
                    if errorlevel 1 (
                        echo ERROR: Could not remove the existing release directory.
                        exit /b 1
                    )
                    mkdir "%RELEASE_DIR%"
                    if errorlevel 1 (
                        echo ERROR: Could not create the release directory.
                        exit /b 1
                    )
                    mkdir "%RELEASE_DIR%\\%FRONTEND_DIR%\\dist"
                    if errorlevel 1 (
                        echo ERROR: Could not create the frontend package directory.
                        exit /b 1
                    )

                    xcopy /I /Y "%WORKSPACE%\\*.py" "%RELEASE_DIR%" >nul
                    if errorlevel 1 (
                        echo ERROR: Could not copy backend files into the release.
                        exit /b 1
                    )
                    copy /Y "%WORKSPACE%\\requirements.txt" "%RELEASE_DIR%" >nul
                    if errorlevel 1 (
                        echo ERROR: Could not copy requirements.txt into the release.
                        exit /b 1
                    )
                    xcopy /E /I /Y "%WORKSPACE%\\%FRONTEND_DIR%\\dist\\*" "%RELEASE_DIR%\\%FRONTEND_DIR%\\dist" >nul
                    if errorlevel 1 (
                        echo ERROR: Could not copy the frontend build into the release.
                        exit /b 1
                    )

                    if not exist "%RELEASE_DIR%\\app.py" (
                        echo ERROR: app.py is missing from the packaged release.
                        exit /b 1
                    )
                    if not exist "%RELEASE_DIR%\\%FRONTEND_DIR%\\dist\\index.html" (
                        echo ERROR: The frontend build is missing from the packaged release.
                        exit /b 1
                    )
                    echo Packaged release: %RELEASE_DIR%
                '''
            }
        }

        stage('Deploy and Verify UAT') {
            options {
                timeout(time: 45, unit: 'MINUTES')
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'taskpilot-uat-db',
                        usernameVariable: 'UAT_DB_USER',
                        passwordVariable: 'UAT_DB_PASSWORD'
                    ),
                    string(
                        credentialsId: 'taskpilot-uat-secret-key',
                        variable: 'UAT_SECRET_KEY'
                    )
                ]) {
                    bat '''
                        set "RELEASE_DIR=%UAT_ROOT%\\releases\\TaskPilot-%BUILD_NUMBER%"
                        set "DEPLOY_DIR=%UAT_ROOT%\\current"
                        set "VENV_DIR=%DEPLOY_DIR%\\.venv"
                        set "LOG_FILE=%UAT_ROOT%\\logs\\taskpilot-uat.log"
                        set "TASKPILOT_ENV_FILE=%DEPLOY_DIR%\\.env"

                        if not exist "%RELEASE_DIR%\\app.py" (
                            echo ERROR: Packaged UAT release was not found.
                            exit /b 1
                        )
                        if not exist "%UAT_ROOT%\\logs" mkdir "%UAT_ROOT%\\logs"
                        if errorlevel 1 (
                            echo ERROR: Could not create the UAT logs directory.
                            exit /b 1
                        )

                        powershell -NoProfile -ExecutionPolicy Bypass -Command "$ErrorActionPreference='Stop'; $ownerPids = @(Get-NetTCPConnection -LocalPort %UAT_PORT% -State Listen -ErrorAction SilentlyContinue | Select-Object -ExpandProperty OwningProcess -Unique); foreach ($ownerPid in $ownerPids) { Stop-Process -Id $ownerPid -Force -ErrorAction Stop }"
                        if errorlevel 1 (
                            echo ERROR: Could not stop the previous UAT process on port %UAT_PORT%.
                            exit /b 1
                        )

                        if exist "%DEPLOY_DIR%" rmdir /S /Q "%DEPLOY_DIR%"
                        if errorlevel 1 (
                            echo ERROR: Could not remove the previous UAT deployment.
                            exit /b 1
                        )
                        mkdir "%DEPLOY_DIR%"
                        if errorlevel 1 (
                            echo ERROR: Could not create the UAT deployment directory.
                            exit /b 1
                        )
                        xcopy /E /I /Y "%RELEASE_DIR%\\*" "%DEPLOY_DIR%" >nul
                        if errorlevel 1 (
                            echo ERROR: Could not copy the release into UAT.
                            exit /b 1
                        )

                        echo Writing UAT configuration without exposing credential values...
                        "%PYTHON_EXE%" -c "import json,os; from pathlib import Path; values={'FLASK_ENV':'development','SECRET_KEY':os.environ['UAT_SECRET_KEY'],'DB_HOST':os.environ['DB_HOST'],'DB_PORT':os.environ['DB_PORT'],'DB_USER':os.environ['UAT_DB_USER'],'DB_PASSWORD':os.environ['UAT_DB_PASSWORD'],'DB_NAME':os.environ['DB_NAME']}; Path(os.environ['TASKPILOT_ENV_FILE']).write_text(chr(10).join(f'{key}={json.dumps(value, ensure_ascii=False)}' for key, value in values.items()) + chr(10), encoding='utf-8')"
                        if errorlevel 1 (
                            echo ERROR: Could not write UAT runtime configuration.
                            exit /b 1
                        )

                        if not exist "%VENV_DIR%\\Scripts\\python.exe" (
                            "%PYTHON_EXE%" -m venv "%VENV_DIR%"
                            if errorlevel 1 (
                                echo ERROR: Could not create the UAT virtual environment.
                                exit /b 1
                            )
                        )
                        "%VENV_DIR%\\Scripts\\python.exe" -m pip install --upgrade pip setuptools wheel
                        if errorlevel 1 (
                            echo ERROR: Could not prepare the UAT Python environment.
                            exit /b 1
                        )
                        "%VENV_DIR%\\Scripts\\python.exe" -m pip install -r "%DEPLOY_DIR%\\requirements.txt"
                        if errorlevel 1 (
                            echo ERROR: Could not install UAT backend dependencies.
                            exit /b 1
                        )

                        echo Initializing the UAT database...
                        "%VENV_DIR%\\Scripts\\python.exe" "%DEPLOY_DIR%\\database.py"
                        if errorlevel 1 (
                            echo ERROR: UAT database initialization failed. Check taskpilot-uat-db and MySQL database permissions.
                            exit /b 1
                        )

                        if exist "%LOG_FILE%" del /Q "%LOG_FILE%"

                        start "TaskPilot-UAT" /B "%VENV_DIR%\\Scripts\\python.exe" "%DEPLOY_DIR%\\app.py" > "%LOG_FILE%" 2>&1
                        powershell -NoProfile -ExecutionPolicy Bypass -Command "$ErrorActionPreference='Stop'; $deadline=(Get-Date).AddSeconds(45); do { try { $response=Invoke-WebRequest -Uri 'http://127.0.0.1:%UAT_PORT%/health' -UseBasicParsing -TimeoutSec 5; if ($response.StatusCode -eq 200 -and $response.Content -match 'healthy') { exit 0 } } catch { }; Start-Sleep -Seconds 2 } while ((Get-Date) -lt $deadline); throw 'UAT health check did not pass within 45 seconds.'"
                        if errorlevel 1 (
                            echo ERROR: UAT health check failed. Application log:
                            if exist "%LOG_FILE%" type "%LOG_FILE%"
                            exit /b 1
                        )
                        echo UAT deployment and health check passed.
                    '''
                }
            }
        }

        stage('Production Approval') {
            steps {
                input(
                    id: 'TaskPilotProductionApproval',
                    message: 'UAT passed. Deploy this release to production?',
                    ok: 'Deploy to production'
                )
            }
        }

        stage('Deploy and Verify Production') {
            options {
                timeout(time: 45, unit: 'MINUTES')
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'taskpilot-prod-db',
                        usernameVariable: 'PROD_DB_USER',
                        passwordVariable: 'PROD_DB_PASSWORD'
                    ),
                    string(
                        credentialsId: 'taskpilot-prod-secret-key',
                        variable: 'PROD_SECRET_KEY'
                    )
                ]) {
                    bat '''
                        set "RELEASE_DIR=%UAT_ROOT%\\releases\\TaskPilot-%BUILD_NUMBER%"
                        set "PROD_DEPLOY_DIR=%PROD_ROOT%\\current"
                        set "PROD_VENV_DIR=%PROD_DEPLOY_DIR%\\.venv"
                        set "PROD_LOG_FILE=%PROD_ROOT%\\logs\\taskpilot-prod.log"
                        set "TASKPILOT_ENV_FILE=%PROD_DEPLOY_DIR%\\.env"

                        if not exist "%RELEASE_DIR%\\app.py" (
                            echo ERROR: The verified UAT release was not found.
                            exit /b 1
                        )
                        if not exist "%PROD_ROOT%\\logs" mkdir "%PROD_ROOT%\\logs"
                        if errorlevel 1 (
                            echo ERROR: Could not create the production logs directory.
                            exit /b 1
                        )

                        powershell -NoProfile -ExecutionPolicy Bypass -Command "$ErrorActionPreference='Stop'; $ownerPids = @(Get-NetTCPConnection -LocalPort %PROD_PORT% -State Listen -ErrorAction SilentlyContinue | Select-Object -ExpandProperty OwningProcess -Unique); foreach ($ownerPid in $ownerPids) { Stop-Process -Id $ownerPid -Force -ErrorAction Stop }"
                        if errorlevel 1 (
                            echo ERROR: Could not stop the previous production process on port %PROD_PORT%.
                            exit /b 1
                        )

                        if exist "%PROD_DEPLOY_DIR%" rmdir /S /Q "%PROD_DEPLOY_DIR%"
                        if errorlevel 1 (
                            echo ERROR: Could not remove the previous production deployment.
                            exit /b 1
                        )
                        mkdir "%PROD_DEPLOY_DIR%"
                        if errorlevel 1 (
                            echo ERROR: Could not create the production deployment directory.
                            exit /b 1
                        )
                        xcopy /E /I /Y "%RELEASE_DIR%\\*" "%PROD_DEPLOY_DIR%" >nul
                        if errorlevel 1 (
                            echo ERROR: Could not copy the verified release to production.
                            exit /b 1
                        )

                        echo Writing production configuration without exposing credential values...
                        "%PYTHON_EXE%" -c "import json,os; from pathlib import Path; values={'FLASK_ENV':'production','SECRET_KEY':os.environ['PROD_SECRET_KEY'],'DB_HOST':os.environ['DB_HOST'],'DB_PORT':os.environ['DB_PORT'],'DB_USER':os.environ['PROD_DB_USER'],'DB_PASSWORD':os.environ['PROD_DB_PASSWORD'],'DB_NAME':os.environ['DB_NAME'],'PORT':os.environ['PROD_PORT'],'HOST':'0.0.0.0'}; Path(os.environ['TASKPILOT_ENV_FILE']).write_text(chr(10).join(f'{key}={json.dumps(value, ensure_ascii=False)}' for key, value in values.items()) + chr(10), encoding='utf-8')"
                        if errorlevel 1 (
                            echo ERROR: Could not write production runtime configuration.
                            exit /b 1
                        )

                        if not exist "%PROD_VENV_DIR%\\Scripts\\python.exe" (
                            "%PYTHON_EXE%" -m venv "%PROD_VENV_DIR%"
                            if errorlevel 1 (
                                echo ERROR: Could not create the production virtual environment.
                                exit /b 1
                            )
                        )
                        "%PROD_VENV_DIR%\\Scripts\\python.exe" -m pip install --upgrade pip setuptools wheel
                        if errorlevel 1 (
                            echo ERROR: Could not prepare the production Python environment.
                            exit /b 1
                        )
                        "%PROD_VENV_DIR%\\Scripts\\python.exe" -m pip install -r "%PROD_DEPLOY_DIR%\\requirements.txt"
                        if errorlevel 1 (
                            echo ERROR: Could not install production backend dependencies.
                            exit /b 1
                        )

                        echo Initializing the production database...
                        "%PROD_VENV_DIR%\\Scripts\\python.exe" "%PROD_DEPLOY_DIR%\\database.py"
                        if errorlevel 1 (
                            echo ERROR: Production database initialization failed. Check taskpilot-prod-db and MySQL database permissions.
                            exit /b 1
                        )

                        if exist "%PROD_LOG_FILE%" del /Q "%PROD_LOG_FILE%"

                        start "TaskPilot-PROD" /B "%PROD_VENV_DIR%\\Scripts\\python.exe" "%PROD_DEPLOY_DIR%\\app.py" > "%PROD_LOG_FILE%" 2>&1
                        powershell -NoProfile -ExecutionPolicy Bypass -Command "$ErrorActionPreference='Stop'; $deadline=(Get-Date).AddSeconds(45); do { try { $response=Invoke-WebRequest -Uri 'http://127.0.0.1:%PROD_PORT%/health' -UseBasicParsing -TimeoutSec 5; if ($response.StatusCode -eq 200 -and $response.Content -match 'healthy') { exit 0 } } catch { }; Start-Sleep -Seconds 2 } while ((Get-Date) -lt $deadline); throw 'Production health check did not pass within 45 seconds.'"
                        if errorlevel 1 (
                            echo ERROR: Production health check failed. Application log:
                            if exist "%PROD_LOG_FILE%" type "%PROD_LOG_FILE%"
                            exit /b 1
                        )
                        echo Production deployment and health check passed.
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "TaskPilot build #${env.BUILD_NUMBER} completed successfully."
        }
        failure {
            echo "TaskPilot build #${env.BUILD_NUMBER} failed. Review the failed stage's console output."
        }
        always {
            echo 'TaskPilot pipeline finished.'
        }
    }
}
