* Who is using port XXX

      Get-Process -Id (Get-NetTCPConnection -LocalPort XXX).OwningProcess