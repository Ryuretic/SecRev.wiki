This file must be saved to the directory /home/cgi-bin/process_data.py

    #!/cgi-bin/process_data.cgi
    
    import cgi
    import cgitb
    cgitb.enable()
    
    def htmlTop():
        print("""Content-type:text/html\n\n
                 <!DOCTYPE html>
                 <html lang="en">
                     <head>
                         <meta charset="utf-8"/>
                         <title> Trusted Agent </title>
                     </head>
                     <body>""")

    def htmlTail():
        print("""</body>
                </html>""")

    def getData():
        formData = cgi.FieldStorage()
        mac = formData.getvalue('mac')
        passkey = formData.getvalue('passkey')
        return mac, passkey

    #main program
    if __name__ == "__main__":
        try:
            htmlTop()
            mac, passkey = getData()
            print("You entered {0}!".format(passkey))
            htmlTail()
        except:
            cgi.print_exception()

