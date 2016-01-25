## terraform memo
### v0.6.8
#### upgrade/downgrade instance types
1. create a instance(eg. t2.micro)
2. terraform apply
3. edit the instance type(eg. t2.nano)
4. terraform apply

インスタンスは再作成（破壊・作成）されるので、初回起動時の情報は何も引き継がない

#### Add security group
1. create a instance(belongs to 'a' security group
2. terraform apply
3. At console, add 'b' security group on the instance
4. terraform apply

Security groupを削除するために、一旦インスタンスが削除されてしまう。


