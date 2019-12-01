### AWS python library

    import boto3
    s3 = boto3.resource('s3')
    b = s3.Bucket('dev.nimrod.tensera')
    for i in b.multipart_uploads.all():
        i.abort()
