// Molecule runs in the test image of this capability (eclipse-slm/slm#97): the execution environment of capability.json
// plus molecule and the molecule drivers (vSphere, OpenStack, docker), built by .github/workflows/build-execution-environment.yml.
// The playbooks are tested with exactly the ansible-core, collections, roles and Python packages they run with in the SLM.
// Tag builds use <image>:<tag>-molecule, all other builds <image>:main-molecule, i.e. the execution environment of main:
// a change of execution-environment/ on a branch is tested here only after its merge (GitHub Actions builds the image
// of every pull request). The job parameter / environment variable MOLECULE_TEST_IMAGE overrides the image.
def testImageRepository = "ghcr.io/eclipse-slm/ansible-ee-docker-swarm"
def testImage = env.MOLECULE_TEST_IMAGE ?: "${testImageRepository}:${env.TAG_NAME ?: 'main'}-molecule"

def scenarios = [
    "ubuntu1804" : [
            ["setup",   "install"],
            ["setup",   "scaleup"],
            ["setup",   "scaledown"],
            ["use",     "deploy"],
            ["use",     "undeploy"],
            ["setup",   "uninstall"],
    ],
    "ubuntu2004": [
            ["setup",   "install"],
            ["setup",   "scaleup"],
            ["setup",   "scaledown"],
            ["use",     "deploy"],
            ["use",     "undeploy"],
            ["setup",   "uninstall"],
    ],
    "ubuntu2204" : [
            ["setup",   "install"],
            ["setup",   "scaleup"],
            ["setup",   "scaledown"],
            ["use",     "deploy"],
            ["use",     "undeploy"],
            ["setup",   "uninstall"],
    ],
    "centos7" : [
            ["setup",   "install"],
            ["setup",   "scaleup"],
            ["setup",   "scaledown"],
            ["use",     "deploy"],
            ["use",     "undeploy"],
            ["setup",   "uninstall"],
    ],
    "centos8" : [
            ["setup",   "install"],
            ["setup",   "scaleup"],
            ["setup",   "scaledown"],
            ["use",     "deploy"],
            ["use",     "undeploy"],
            ["setup",   "uninstall"],
    ]
]

parallel_stages = [:]

for (kv in mapToList(scenarios)) {
    def platform = kv[0]
    def testList = kv[1]

    parallel_stages[platform] = {
        docker.image(testImage).inside('-u root') {

            try {
                stage("${platform} - Dependencies") {
                    // Only the test-only create/destroy role (root requirements.yml); everything the playbooks need is
                    // part of the image. Installed into the roles path of this container.
                    sh "ansible-galaxy role install -r requirements.yml"
                }

                stage("${platform} - Create") {
                    //                sh " cd ./roles/setup && molecule reset -s install-${platform} && molecule create -s install-${platform}"
                    sh " cd ./roles/setup && molecule create -s install-${platform}"
                }

                for (int i = 0; i < testList.size(); i++) {
                    def role = testList[i][0]
                    def scenario = testList[i][1]

                    stage("${platform} - ${scenario}") {
                        sh "cd ./roles/${role} && molecule test -s ${scenario}-${platform}  --destroy never"
                    }
                }
            } finally {
                stage("${platform} - Destroy") {
                    sh "cd ./roles/setup && molecule destroy -s install-${platform}"
                }
            }

        }
    }
}


node {
    checkout scm

    // inside() does not pull an image that is already present: pull the current :main-molecule
    echo "Test image: ${testImage}"
    docker.image(testImage).pull()

    withCredentials([usernamePassword(
            credentialsId: 'jenkins_infra_account',
            usernameVariable: 'VSPHERE_USER',
            passwordVariable: 'VSPHERE_PASSWORD'
    )]) {

        parallel(parallel_stages)

    }
}

@NonCPS
List<List<?>> mapToList(Map map) {
    return map.collect { it ->
        [it.key, it.value]
    }
}