pipeline {
    agent none

    parameters {
        booleanParam(
            name: 'RUN_TERRAFORM',
            defaultValue: false,
            description: 'Run Terraform CI stages when a Terraform agent is available'
        )
    }

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    stages {

        // ==========================================
        // TERRAFORM CI
        // ==========================================

        stage('Terraform CI') {

            when {
                beforeAgent true
                expression { params.RUN_TERRAFORM }
            }

            agent {
                label 'terraform'
            }

            stages {

                stage('Terraform Git Checkout') {
                    steps {
                        git branch: 'Workspace_DevOps',
                            url: 'https://github.com/Mathanmraj/Workspace_DevOps.git'
                    }
                }

                stage('Terraform Format Check') {
                    steps {
                        dir('Terraform') {
                            sh '''
                                set -eu

                                terraform version
                                terraform fmt -check -recursive
                            '''
                        }
                    }
                }

                stage('Terraform Initialization') {
                    steps {
                        dir('Terraform') {
                            sh '''
                                set -eu
                                terraform init -input=false -no-color
                            '''
                        }
                    }
                }

                stage('Terraform Validation') {
                    steps {
                        dir('Terraform') {
                            sh '''
                                set -eu
                                terraform validate -no-color
                            '''
                        }
                    }
                }

                stage('Terraform Plan') {
                    steps {
                        dir('Terraform') {
                            sh '''
                                set -eu

                                terraform plan \
                                    -input=false \
                                    -no-color \
                                    -out=tfplan

                                terraform show -no-color tfplan > tfplan.txt

                                tail -n 20 tfplan.txt
                            '''
                        }
                    }
                }
            }

            post {
                success {
                    archiveArtifacts(
                        artifacts: 'Terraform/tfplan.txt',
                        fingerprint: true
                    )

                    echo 'Terraform plan report archived.'
                }
            }
        }

        // ==========================================
        // ANSIBLE CD
        // ==========================================

        stage('Ansible CD') {

            agent {
                label 'ansible && !terraform'
            }

            environment {
                PATH = '/opt/ansible-venv/bin:/opt/java/openjdk/bin:/usr/local/bin:/usr/bin:/bin'
                ANSIBLE_HOST_KEY_CHECKING = 'True'
            }

            stages {

                stage('Git Checkout') {
                    steps {
                        git branch: 'Workspace_DevOps',
                            url: 'https://github.com/Mathanmraj/Workspace_DevOps.git'
                    }
                }

                stage('Repository Verification') {
                    steps {
                        sh '''
                            set -eu

                            echo "===== Repository Commit ====="
                            git log -1 --oneline

                            echo "===== Ansible Files ====="
                            find Ansible -maxdepth 3 -type f | sort
                        '''
                    }
                }

                stage('Ansible Configuration') {
                    steps {
                        sh '''
                            set -eu

                            export ANSIBLE_CONFIG="$WORKSPACE/Ansible/ansible.cfg"

                            echo "===== Ansible Version ====="
                            ansible --version

                            echo "===== Ansible Configuration ====="
                            ansible-config dump --only-changed

                            echo "===== Inventory Validation ====="
                            ansible-inventory \
                                -i "$WORKSPACE/Ansible/inventory/hosts.ini" \
                                --graph
                        '''
                    }
                }

                stage('Ansible Syntax Check') {
                    steps {
                        sh '''
                            set -eu

                            export ANSIBLE_CONFIG="$WORKSPACE/Ansible/ansible.cfg"

                            ansible-playbook \
                                -i "$WORKSPACE/Ansible/inventory/hosts.ini" \
                                --syntax-check \
                                "$WORKSPACE/Ansible/playbooks/site.yml"
                        '''
                    }
                }

                stage('SSH and Ansible Connectivity') {
                    steps {
                        sshagent(credentials: ['jenkins-linux-target']) {
                            sh '''
                                set -eu

                                export ANSIBLE_CONFIG="$WORKSPACE/Ansible/ansible.cfg"

                                echo "===== SSH Authentication ====="

                                ssh -o BatchMode=yes \
                                    -o StrictHostKeyChecking=yes \
                                    ansible@Linux_Target \
                                    'hostname && whoami && python3.12 --version'

                                echo "===== Ansible Ping ====="

                                ansible Linux_Target \
                                    -i "$WORKSPACE/Ansible/inventory/hosts.ini" \
                                    -m ping
                            '''
                        }
                    }
                }

                stage('Ansible Check Mode') {
                    steps {
                        sshagent(credentials: ['jenkins-linux-target']) {
                            sh '''
                                set -eu

                                export ANSIBLE_CONFIG="$WORKSPACE/Ansible/ansible.cfg"

                                echo "===== Ansible Check Mode ====="

                                ansible-playbook \
                                    -i "$WORKSPACE/Ansible/inventory/hosts.ini" \
                                    --check \
                                    --skip-tags nginx_service \
                                    "$WORKSPACE/Ansible/playbooks/site.yml"
                            '''
                        }
                    }
                }

                stage('Nginx Deployment') {
                    steps {
                        sshagent(credentials: ['jenkins-linux-target']) {
                            sh '''
                                set -eu

                                export ANSIBLE_CONFIG="$WORKSPACE/Ansible/ansible.cfg"

                                echo "===== Deploying Nginx ====="

                                ansible-playbook \
                                    -i "$WORKSPACE/Ansible/inventory/hosts.ini" \
                                    "$WORKSPACE/Ansible/playbooks/site.yml"
                            '''
                        }
                    }
                }

                stage('Nginx Verification') {
                    steps {
                        sshagent(credentials: ['jenkins-linux-target']) {
                            sh '''
                                set -eu

                                export ANSIBLE_CONFIG="$WORKSPACE/Ansible/ansible.cfg"

                                echo "===== Nginx Configuration Test ====="

                                ansible Linux_Target \
                                    -i "$WORKSPACE/Ansible/inventory/hosts.ini" \
                                    -b \
                                    -m command \
                                    -a "nginx -t"

                                echo "===== Nginx HTTP Verification ====="

                                ansible Linux_Target \
                                    -i "$WORKSPACE/Ansible/inventory/hosts.ini" \
                                    -m uri \
                                    -a "url=http://127.0.0.1 status_code=200"

                                echo "===== Nginx Verification Successful ====="
                            '''
                        }
                    }
                }
            }
        }
    }

    post {
        success {
            echo '===== PIPELINE SUCCESS ====='
            echo 'Selected Terraform CI and Ansible CD stages completed successfully.'
        }

        failure {
            echo '===== PIPELINE FAILED ====='
            echo 'Review the failed stage and Jenkins console output.'
        }

        always {
            echo '===== PIPELINE COMPLETED ====='
        }
    }
}
