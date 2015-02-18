@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml


{{{{{{ blue-modern
  alice->bob: Test
  bob->alice: Test response
}}}}}}