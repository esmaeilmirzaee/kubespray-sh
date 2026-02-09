ansible -i inventory/mycluster/hosts2.yml -m ping etcd -e ansible_user=fedora

```bash
ansible-playbook --inventory inventory/sahand-stg/inventory.yml --extra-vars @inventory/sahand-stg/custom_vars.yml --become --become-user root cluster.yml --flush-cache --check
```

