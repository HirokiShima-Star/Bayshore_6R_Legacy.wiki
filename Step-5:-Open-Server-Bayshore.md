Open CMD on folder Bayshore

Then run

yarn prisma generate

and

yarn prisma migrate deploy

If the migrations folder isn't there, it's most likely moved in. schema.prisma

or
npx prisma db push

Finally, then type yarn dev where you open CMD in the Bayshore folder.