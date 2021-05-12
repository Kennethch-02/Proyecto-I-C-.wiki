# Interpreter

Este método es el encargado de interpretar el código escrito en el IDE de C!. Este va avanzando línea por línea analizando los datos escritos y comprobando el tipo de variables que se crean para luego ser agregadas a un QString para enviarlo al server por medio de un Socket.
Un ejemplo en código de cómo interpretea el código escrito en el IDE:

```c++
void MainWindow::Interpreter(){
    Line+=1;
    ui->APLICATION_LOG->setText("Interpretando el codigo");
    if (Line == List_size){
        ui->ProgressBar->setValue(100);
    }else{
        ui->ProgressBar->setValue(Line*(100/List_size));
    }
    QString txt_interpreter = List_Code[0];
    //Interpretacion basica del codigo
    ui->TEXT_CODE->append(List_Code[0]);
    ui->TEXT_CODE->selectAll();
    List_Code.pop_front();
    //Interpretacion Avanzada del codigo
    if (txt_interpreter.split(" ")[0] == "int"){
        Message.type = "Data";
        Message.action = "Set";
        Message.data = txt_interpreter.split("int ")[1];
        Send_Message();
    }
    if (txt_interpreter.split(" ")[0] == "long"){
        //qlonglong

    }
```

# TextChanged

Este método nos permite analizar el código escrito en el IDE C! en tiempo real para detectar errores de escritura en cada línea, detectando cuando falta un elemento o cuando una variable es declarada incorrectamente.
Un ejemplo en código de cómo analiza en tiempo real el código escrito en el IDE:

```c++
void MainWindow::on_TEXT_CODE_textChanged()
{
    //Numera el num line
    QStringList a = ui->TEXT_CODE->toPlainText().split("\n");
    ui->NUM_LINE->clear();
    for(int i = 0; i<a.size(); i++){
        ui->NUM_LINE->append(QString::number(i));
    }
    //Check en vivo del codigo
    int contador = 0;
    bool Correct = false;
    QString tipo;
    QString var = "";
    in_struct = false;
    for (QString line : a){
        if(line.size() > 0){
            if (line.split(" ")[0] != "//"){
                for (QString str : variables){
                    if (str == line.split(" ")[0]){
                        Correct = true;
                        var = str;
                    }
                }
                if (!Correct and !in_struct){
                    tipo = "invalid type";
                    line = QString::number(contador);
                    Errors.append("Error: "+tipo+" Line: " + line);              }
                if (var != "struct" and var != "reference" and var != ""){
                    if (!line.endsWith(";")){
                        tipo = "without ;";
                        line = QString::number(contador);
                        Errors.append("Error: "+tipo+" Line: " + line);
                    }else if(line.endsWith(";")){
                        line.remove(";");
                        QStringList x = line.split(" ");
                        x.removeAll("");
                        qDebug()<<x;
                        int size  = x.size();
                        if(size != 2 and size != 4){
                            if(line.split(" ")[0] != "}"){
                                tipo = "invalid declaration";
                                line = QString::number(contador);
                                Errors.append("Error: "+tipo+" Line: " + line);
                            }
                        }
                        line.append(";");
                    }
                }
                if (var == "struct"){
                    in_struct = true;
                    var = "";
                    if(!line.endsWith("{")){
                        tipo = "without {";
                        line = QString::number(contador);
                        Errors.append("Error: "+tipo+" Line: " + line);
                    }
                }
                if (var == "reference"){

                }
            }
            if(line[0] == "}" and in_struct){
                if(!line.endsWith(";")){
                    tipo = "without ;";
                    line = QString::number(contador);
                    Errors.append("Error: "+tipo+" Line: " + line);
                }
                else if(line.endsWith(";")){
                    QStringList a  = line.split(" ");
                    if (a.size() > 1){
                        if(a[1].size() == 1){
                            tipo = "without class";
                            line = QString::number(contador);
                            Errors.append("Error: "+tipo+" Line: " + line);
                        }else if (a[1].size() > 1){
                            in_struct = false;
                        }
                    }
                    else{
                        tipo = "need use space";
                        line = QString::number(contador);
                        Errors.append("Error: "+tipo+" Line: " + line);
                    }
                }
            }
            Correct = false;
            contador += 1;
        }
    }
    if(!Errors.isEmpty()){
        ui->APLICATION_LOG->setText(Errors.back());
        ui->BTN_RUN->setDisabled(true);
    }else{
        ui->APLICATION_LOG->setText("Correct");
        ui->BTN_RUN->setDisabled(false);
    }
    Errors.clear();
}
```
