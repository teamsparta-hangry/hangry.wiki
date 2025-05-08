# Helm을 이용한 Kafka 컨테이너 실행 트러블슈팅

## 1. Before — 수동 배포 실패

- Spring에서 직접 작성한 `kafka-deployment.yml`과 `kafka-service.yml`을 통해 Kafka를 배포하려고 시도함

```yaml
Error: persistentvolumeclaim "data-kafka-0" is pending: no storage class
```

- PVC 오류로 인해 Kafka Pod가 Pending 상태에서 실행되지 않음
- Kubernetes 클러스터에 기본 StorageClass가 없어 PVC 요청이 처리되지 않음

```yaml
pod kafka-0 is pending: no volume provisioner available
no persistent volumes available for this claim and no storage class is set
```

<br>

## 2. After 1 — Helm Chart 사용 시도

- Bitnami의 Kafka Helm Chart를 활용하여 Kafka를 설치함
- Helm Chart도 내부적으로 PVC를 요청했으나, 클러스터에 StorageClass가 없어서 동일한 오류 발생
- 결국 Helm 배포 또한 Kafka Pod가 Pending 상태에서 멈춤

<br>

## 3. After 2 — 기본 StorageClass 설정

- 로컬 환경용 `local-path-provisioner`를 설치하고, 이를 기본 StorageClass로 지정함

```yaml
# local-path StorageClass 설치
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/
master/deploy/local-path-storage.yaml

# 기본 StorageClass로 지정
kubectl patch storageclass local-path -p '{"metadata": {"annotations":
{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

- PVC 문제 해결로 Kafka Pod가 정상적으로 시작되었지만, SASL 인증 설정 문제로 Kafka가 내부적으로 동작하지 않음
- Helm Chart의 기본 인증 설정과 충돌이 발생하며 지속적인 인증 실패가 로그에 기록됨

```yaml
listener.security.protocol.map=CLIENT:SASL_PLAINTEXT,INTERNAL:SASL_PLAINTEXT,CONTROLLER:SASL_PLAINTEXT

listener.name.client.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required user_user1="QmvgOaibE5";
listener.name.client.scram-sha-256.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required;
listener.name.client.scram-sha-512.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required;

listener.name.controller.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="controller_user" password="LzvsnaLyre" user_controller_user="LzvsnaLyre" user_user1="QmvgOaibE5";
listener.name.controller.scram-sha-256.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="controller_user" password="LzvsnaLyre";
listener.name.controller.scram-sha-512.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="controller_user" password="LzvsnaLyre";

listener.name.internal.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="inter_broker_user" password="EGm6Ss407r" user_inter_broker_user="EGm6Ss407r" user_user1="QmvgOaibE5";
listener.name.internal.scram-sha-256.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="inter_broker_user" password="EGm6Ss407r";
listener.name.internal.scram-sha-512.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username="inter_broker_user" password="EGm6Ss407r";
```

<br>

## 4. After 3 — Helm values 수정 및 인증 비활성화

- value.yaml의 `auth` 및 `listeners` 설정을 커스터마이징하여 인증을 비활성화하고, 모든 프로토콜을 PLAINTEXT로 변경함

```yaml
listener.name.client.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required user_user1="QmvgOaibE5";
listener.name.internal.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="inter_broker_user" password="EGm6Ss407r";
listener.name.controller.plain.sasl.jaas.config=org.apache.kafka.common.security.plain.PlainLoginModule required username="controller_user" password="LzvsnaLyre";
listener.security.protocol.map=CLIENT:SASL_PLAINTEXT,INTERNAL:SASL_PLAINTEXT,CONTROLLER:SASL_PLAINTEXT
```

- 기존 Helm Chart에 포함된 기본 설정 값들과 충돌하지 않도록, 필요하지 않은 `sasl` 및 사용자 목록도 제거함

```yaml
listeners:
  client:
    containerPort: 9092
    protocol: PLAINTEXT
  controller:
    name: CONTROLLER
    containerPort: 9093
    protocol: PLAINTEXT
  interbroker:
    name: INTERNAL
    containerPort: 9094
    protocol: PLAINTEXT
  external:
    name: EXTERNAL
    containerPort: 9095
    protocol: PLAINTEXT

auth:
    enabled: false
    clientProtocol: PLAINTEXT
    interBrokerProtocol: PLAINTEXT
    controllerProtocol: PLAINTEXT

sasl:
  enabledMechanisms: []
  interBrokerMechanism: ""
  controllerMechanism: ""
  client:
    users: []
    passwords: []
```

- 최종적으로:
  - 모든 Kafka 통신 경로(client, controller, interbroker, external)를 PLAINTEXT로 설정
  - 인증 기능(auth, sasl)을 완전히 비활성화하여 Kafka가 내부 인증 없이 실행되도록 구성
- 이 과정을 통해 Helm을 통한 Kafka 설치 및 실행을 성공함
